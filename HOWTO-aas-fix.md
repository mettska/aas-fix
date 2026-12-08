# How to get Jolla's Android AppSupport (AAS) on the Xperia 10 IV and 10 V community port

This will help you to get AAS running on shark's Community Ports on the Xperia 10 IV (Murray - pdx225) and the Xperia 10 V (Zambezi - pdx235).

You'll find shark's port on: https://github.com/sharks-dev/sailfish-on-murray 
and: https://github.com/sharks-dev/sailfish-on-zambezi

And you'll find the needed AAS files on: your other phone.... I won't tell you, how you get the files. But you need a running phone with AAS-Support and license and a little bit of knowledge of `zypper`. **And I have to clarify that you need files for AAS-15! As the my Jolla C2 (with SFOS 5.2.0.22) is still running AAS-13, in its repos you already find the files for AAS-15.** And you'll need them. The files from AAS-13 wont run on your Xperia. 

Install AAS first, than you'll notice, that it won't start.

This is a workaround, not a real fix. It changes one line in one file. Use it **at your own risk** and keep the backup. If you are not interested in the background jump to step 3.

## 1. The symptom

After install, AAS does not start: `appsupport@defaultuser` never comes up, and
`appsupport-prepare@defaultuser` fails with exit code 32.

```
systemctl status appsupport-prepare@defaultuser appsupport@defaultuser
```

## 2. What the problem seems to be

`/opt/appsupport/init/appsupport-prepare` runs `appsupport-generate-config` and
treats any non-zero exit as a failure:

```
$GENERATE_CONFIG --configs ... || exit 32
```

`appsupport-generate-config` writes its config completely and then crashes
while the process exits:

```
linker_tls.cpp:93: unregister_tls_module CHECK 'mod.static_offset == SIZE_MAX' failed
```

(SIGABRT, exit code 134). So the real work is done, but the crash makes
`appsupport-prepare` give up. The same abort happens for plain `getprop`:

```
getprop ro.build.version.release; echo "exit: $?"     # prints the value, then exit: 134
```

If you see exit 134 and the `linker_tls.cpp:93` line, you have this problem.

### Where the crash comes from (analysis, not proof)

- A gdb backtrace of `getprop` shows the abort in libhybris' Bionic-derived linker:
  `unregister_tls_module` <- `soinfo_unload` <- `do_dlclose` <- exit handlers.
  So a library is unloaded (`dlclose`) at process exit, and the linker's
  sanity check refuses it.
- Of the 8 Android libraries `getprop` loads, only `libc++.so` (from the
  Android 15 based system) has a TLS segment (16 bytes).
- In libhybris' "q" linker, `linker_finalize_static_tls()` is only called from
  `linker_main()`, the entry point of a real Android linker process. In libhybris
  that path appears not to run (a gdb breakpoint on it was never hit). So every
  library with TLS gets a *static* TLS slot, and unloading it later trips the
  check, which expects slots of unloaded libraries to be dynamic.
- Older Android bases did not have TLS in `libc++.so`, which would explain why
  this was not noticed before.

This analysis comes from reading the libhybris sources (package
`libhybris-debugsource`).

## 3. What the workaround does

It changes the check in `appsupport-prepare` so that the crash is accepted only if
the generated config is complete. The config file contains `HostPowerEnabled=` when
it was written fully. Any other failure still ends with exit 32.

## 4. The manual fix

Log in to your phone with ssh or open the terminal (both is possible after activating the `developer tools`). Do everything as root (`devel-su`).

**4.1 Check the file (optional) and make a backup (better not optional)**

```
F=/opt/appsupport/init/appsupport-prepare
grep -n 'GENERATE_CONFIG --configs' "$F"
```
and do the backup:
```
cp -p "$F" /root/appsupport-prepare.orig
```

The `grep` must show exactly one line ending in `|| exit 32`. If it looks different,
stop: the package may have changed and this recipe no longer applies.

**4.2 Apply the change**

```
sed -i '/^\$GENERATE_CONFIG --configs/ s#|| exit 32$#|| grep -q "^HostPowerEnabled=" "${APPSUPPORT_CONFIG_PATH}.tmp/appsupport.conf" || exit 32#' "$F"
```

**4.3 Check the result (optional)**

```
bash -n "$F" && echo "syntax OK"
grep -n 'GENERATE_CONFIG --configs' "$F"
```

The line should now end with
`|| grep -q "^HostPowerEnabled=" "${APPSUPPORT_CONFIG_PATH}.tmp/appsupport.conf" || exit 32`.
Typos in the file name or the marker are the usual failure here, so compare carefully.

**4.4 Start AAS**

```
systemctl reset-failed appsupport-prepare@defaultuser appsupport@defaultuser
systemctl start appsupport@defaultuser
systemctl is-active appsupport@defaultuser
```

`active` means AAS runs. If not, have a look at
`journalctl -u appsupport-prepare@defaultuser -u appsupport@defaultuser`.

## 5. Things to know

- **Package updates overwrite the file.** After updating `aliendalvik-configs`, repeat
  steps 4.1 to 4.4. The `grep` in 4.1 tells you whether the line is still the original.
- **Revert** by copying the backup back: `cp -p /root/appsupport-prepare.orig "$F"`.
- **Camera in AAS:** the camera doesn't seem to be present after boot. You have to restart AAS to use the camera inside of AAS.
- This fix does not remove the underlying crash. `getprop` and other libhybris
  tools will still exit with 134 at the end; they just do their job first.
