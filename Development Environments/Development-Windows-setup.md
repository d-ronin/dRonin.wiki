See https://dronin.readme.io/docs/development-setup-windows and https://dronin.readme.io/docs/tracking-development-with-git

# MSVC/WinDbg

If you're debugging release builds, or crash dumps from autotown, add `https://crash.dronin.tracer.nz/symsrv` to your symbol path (preferably to the end so MS servers are hit first). PDBs for official releases are all kept there.