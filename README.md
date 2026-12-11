# rg556-fex-fpnt

Builds of Valve's FEX (the copy shipped in Proton ARM64) with the FramePointerNonTSO option, for the Anbernic RG556.
Only `libwow64fex.dll` and `libwow64fex.so` (32-bit Windows games) are built.

- Run the workflow with `gh workflow run fex-fpnt.yml -f hash=<commit>`. The commit is the `g<hash>` part of the
  `FEX-YYMM-N-g<hash>` string inside the stock `libwow64fex.dll`.
- Each build is published as release `fex-fpnt-<hash7>` with `SHA256SUMS`.
- The patch is `0001-framepointer-nontso-ab1f.patch`. The DiskCache FormatVersion is raised by 30000, so these
  builds never use cache entries written by stock FEX.
- FPNT treats RBP-based accesses as thread-private and skips TSO ordering for them. This is unsafe for code that
  uses RBP as a general pointer to shared data. It is turned on per launch with `FEX_FRAMEPOINTERNONTSO=1`.

FEX is MIT licensed: https://github.com/FEX-Emu/FEX
