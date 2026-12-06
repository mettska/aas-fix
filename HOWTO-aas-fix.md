# How to get Jolla Android AppSupport (AAS) starting on the Xperia 10 IV community port

Tested on: Sony Xperia 10 IV (`pdx225`, `xqcc72`), Sharks Lineage-22.2 SailfishOS
community port, SFOS 5.2.0.22, AppSupport 15 packages from the Jolla C2 repo
(`aliendalvik 2.6.0`, `aliendalvik-configs 15.0.7`), libhybris `0.0.5.58-1.1.2.bso`.

This is a **workaround**, not a real fix. It changes one line in one file. It was
verified on one device only; use it at your own risk and keep the backup.

## 1. The symptom

AAS does not start: `appsupport@defaultuser` never comes up, and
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

`appsupport-generate-config` writes its config **completely** and then crashes
**while the process exits**:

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
`libhybris-debugsource`) and is **not verified** by a patched libhybris. The right
place for a real fix is libhybris itself. One idea (untested, may be wrong) is to
skip unregistering TLS modules that have a static slot instead of aborting:

```diff
 void unregister_soinfo_tls(soinfo* si) {
   soinfo_tls* si_tls = si->get_tls();
   if (si_tls == nullptr || si_tls->module_id == kTlsUninitializedModuleId) {
     return;
   }
+  if (get_tls_module(si_tls->module_id).static_offset != SIZE_MAX) {
+    return;
+  }
   return unregister_tls_module(si);
 }
```

Simply calling `linker_finalize_static_tls()` is probably not safe: libhybris relies
on static slots (see UBports libhybris MR 38 / libhybris PR 543).

## 3. What the workaround does

It changes the check in `appsupport-prepare` so that the crash is **accepted only if
the generated config is complete**. The config file contains `HostPowerEnabled=` when
it was written fully. Any other failure still ends with exit 32.

## 4. The manual fix

Everything as root. Adjust `defaultuser` if your user has another name.

**4.1 Check the file and make a backup**

```
F=/opt/appsupport/init/appsupport-prepare
grep -n 'GENERATE_CONFIG --configs' "$F"
cp -p "$F" /root/appsupport-prepare.orig
```

The `grep` must show exactly one line ending in `|| exit 32`. If it looks different,
stop: the package may have changed and this recipe no longer applies.

**4.2 Apply the change**

```
sed -i '/^\$GENERATE_CONFIG --configs/ s#|| exit 32$#|| grep -q "^HostPowerEnabled=" "${APPSUPPORT_CONFIG_PATH}.tmp/appsupport.conf" || exit 32#' "$F"
```

**4.3 Check the result**

```
bash -n "$F" && echo "syntax OK"
grep -n 'GENERATE_CONFIG --configs' "$F"
```

The line should now end with
`|| grep -q "^HostPowerEnabled=" "${APPSUPPORT_CONFIG_PATH}.tmp/appsupport.conf" || exit 32`.
Typos in the file name or the marker are the usual failure here, so compare carefully.
If something is wrong, restore: `cp -p /root/appsupport-prepare.orig "$F"`.

**4.4 Start AAS**

```
systemctl reset-failed appsupport-prepare@defaultuser appsupport@defaultuser
systemctl start appsupport@defaultuser
systemctl is-active appsupport@defaultuser
```

`active` means AAS runs. If not, look at
`journalctl -u appsupport-prepare@defaultuser -u appsupport@defaultuser`.

## 5. Things to know

- **Package updates overwrite the file.** After updating `aliendalvik-configs`, repeat
  steps 4.1 to 4.4. The `grep` in 4.1 tells you whether the line is still the original.
- **Revert** by copying the backup back: `cp -p /root/appsupport-prepare.orig "$F"`.
- **Camera in AAS:** in one test the camera app failed on the first start after boot
  (the host camera provider crashed once and the container kept a stale connection).
  Restarting AAS fixed it: `systemctl restart appsupport@defaultuser`.
  The cause of the camera crash is not understood.
- This fix does not remove the underlying crash. `getprop` and other libhybris
  tools will still exit with 134 at the end; they just do their job first.

## 6. Reporting

If you work on libhybris or the port: the reproducer is `getprop; echo $?` (exit 134,
`linker_tls.cpp:93`). Backtrace and analysis are above. Corrections are welcome.
