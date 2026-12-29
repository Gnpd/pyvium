# IviumSoft compatibility

Every pyvium release bundles one build of the IviumSoft *Software Development Driver* DLL
(`Ivium_remdriver64.dll` / `IVIUM_remdriver.dll`). The table lists which IviumSoft release each
pyvium version ships, read from the DLL bundled at each release.

| IviumSoft release | DLL build (`IV_VersionDllFileStr()`) | Driver API (`IV_VersionDll()`) | pyvium versions | On PyPI |
| --- | --- | --- | --- | --- |
| **4.1261** | 4.1261.10524 | 203 | 0.3.1rc1 | 0.3.1rc1 |
| 4.1247 | 4.1247.10407 | 203 | 0.3.0rc4, 0.3.0rc5, **0.3.0** | 0.3.0 |
| 4.1242 | 4.1242.10368 | 203 | 0.3.0rc1 to 0.3.0rc3 | |
| 4.1239 | 4.1239.10334 | 202 | 0.2.0, 0.2.1, 0.2.2 | 0.2.0, 0.2.1, 0.2.2 |
| 4.1221 | 4.1221.10224 | 200 | 0.1.21 | 0.1.21 |
| 4.1170 | 4.1170.9797 | 200 | 0.1.19beta to 0.1.21beta | |
| 4.1127 | 4.1127.8822 | 200 | 0.1.16beta to 0.1.18beta | |
| 4.1100 | 4.1100.8442 | 200 | 0.1.4beta to 0.1.15beta | |
| 4.1093 | 4.1093.8319 | 200 | 0.1.1a9 to 0.1.3beta | |
| 4.1084 | 4.1084.8229 | 200 | 0.1.1a6 and earlier | |

"On PyPI" lists the versions currently installable with `pip install pyvium==<version>`
(pre-releases need the exact version). The other versions are not available on PyPI.

## Choosing a version

- Pick a pyvium version whose **driver API version** matches the one your IviumSoft release
  requires, and prefer the newest such version. The driver can check the match for you:

  ```python
  from pyvium import Pyvium

  Pyvium.open_driver()
  print(Pyvium.get_iviumsoft_version(), Pyvium.get_dll_version(), Pyvium.check_dll_version())
  ```

  `check_dll_version()` returns `True` when the bundled DLL matches what the running IviumSoft
  requires.

## Notes

- Older DLLs report the build as one run-together string (`4.123910334` for 4.1239 build 10334);
  from 4.1242 it is dotted (`4.1242.10368`). The table normalises both.
- The 32-bit and 64-bit DLLs of a release are updated together.
- See `docs/method_list.md` for the functions available on the bundled DLL and the
  [CHANGELOG](../CHANGELOG.md) for what each DLL update changed.
