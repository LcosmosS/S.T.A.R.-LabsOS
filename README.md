# STAR-LabsOS

**A bespoke Fedora-based desktop operating system for scientific computing, astronomy, mathematical research, security research, software development, and gaming.**

The logo below is a 76-column presentation derivative of the canonical ASCII artwork. Empty outer margins are removed, then the remaining image is proportionally resampled; the canonical source asset is unchanged.

```text
                                    .
                                    .
                                   .:.
                                   .-.
                                  .:=..
                                  .:+:.
                        .      ....-#:....     .
                         .::.......+%-.......::.
                          .-+=....:+%=::..:=+:.
                         ...-##+---*%+---+#*:...
                        .....:+%%*+##*+*%%=.....                           .
               .............::-=###*=*##*=-:.............                  .
     ......:::--====++++*********+-:.:=**********++++====--:::......
     .....:::--===+++****#######*+-..:=+*########***+++===--:::.....       .
              ..............::-=##*+=+##*=-::..............                .
                        ......+%%*+*#*+*%#=......                          .
                         ...-#%+---*%+=--*%*:...
                          .-*=:..::+%=::..:=+:.
                         .::.......=%-.......::.
                        ..    .....-#:....     .
                                  .:+..
                                  .:=..
                                   .:.
                                   .:
                                    .
                                    .
```
---------------------------------------------------+=-.:-----::::::::::::::::::::::::::::::::::::::::::::::::::::.
--------------------------------------------------:+@-.:---::::::::::::::::::::::::::::::::::::::::::::::::::::::.
--------------------------------------------------:=@-.:--::----:::::::::::::::::::::::::::::::::::::::::::::::::.
-----:::::-----------------------::---------------:%#+.:-:------:::::::::::::::::::::::::::::::::::::::::::::::::.
--------:----------------------------------------:-@#+.:-----::::::::::::::::::::::::::::::::::::::::::::::::::::.
:::::--------------------------------------------:-##*::---------:-:::::::::::::::::::::::::::::::::::::::::::::::.
:::::::---------------:::::----------------------:-##*::---------:::::::::::::::::::::::::::::::::::::::::::::::: 
::::::::::::::::::---:::::-----------------------:+##=::---------::::-::::::::::::::::::::::::::::::::::::::::::: 
:::::::::::-::::::::::-----:----------------------*##=-:------------------::::::::::::::::::::::::::::::::::::::: 
::::::::::::::::::::-------::::-------------------=##%+:--------:--------:::::::::::::::::::::::::::::::::::::::: 
::::::::::::::::::::::::::::::-----+--------+--+--@##@+:------------+*+:::::::::::::::::::::::::::::::::::::::::: 
:::::::::::::::::::::::::::---------+*-------+++-+####*--+--+--+--+%+:.::-:-::::::::::::::::::::::::::::::::::::: 
:::::::::::::::::::-::::----:::--::::+=*--++++++-=####=++++++++-=%+..:--::-:::::::::::::::::::::::::::::::::::::: 
::::::::::::::::::::::::::::------------==+++**++%####%+**+*++=@*::-----::::::::::::::::::::::::::::::::::::::::: 
:::::::::::::::::::::::::---:-----------:-%#@-+*+@####@*+*+*#@+:------------::::::::::::::::::::::::::::::::::::. 
:::::::::::::::::::::::::--------------++--:%#@++######=-@##+-+*+++---------::::::::::::::::::::::::::::::::::::. 
:---------------------------------+++++++++*++=###########-*==*++++++--------------:::::::::::::::::::::::::::::: 
+%=***--+::--:-------++++**==%%@@@@################################@@%%===***++++++------------::-++-+%%*-+@@=:*@
::..+*+-*-*===========%%%%%%@@@#############################################@@@@@@@@@@%%%%%%%%=-:*=+::+-::.:.....
:::::::::::........................::::::---+**@########@=**++--:-::::................:..:::...:::..:::::.::::::: 
:::::::::::::::::::::::::::::------------++**=##=######@@@=**+++++---------:::::::::::::::::::::::::::::::::::::. 
::::::::::::::::::::::::::::---::---::-+:-+*%%--*#####@*+*%%=-++------::::::::::::::::::::::::::::::::::::::::::: 
:::::::::::::::::::::::::::::::::-::-----+%=:-+++#####%*++++==*----:--::::::::::::::::::::::::::::::::::.:::::::. 
:::::::::---::::::::::::::::::::-:::--:+%*::--+++@####=+++-+--*@+:--::-:::::::::::::::::::::::::::::..::::::..... 
:::::::-::::::::::::::::::::::-:::--:-*-:::------%####*-----+-::+*+::-::--::::::::::::::::::::::::::..::::::::::. 
::::::--::::::::::::::::::::::::--:=*:.::::------=###@*--------:.:+*=::::::::::::::::::::::::::::::::::....... 
:::::::::::::::::::::::::::::::::**:.::-::-------*###%+:-----::--::.:++::::::::::::::::::::::::.:::::::::::...::. 
:::::::::::::::::::::::::::::--++..:::::::------:+@##%-:--:--::::::::.:++-:.:::::::::::::::::::::::........::.... 
::::::::-:::::::::::::::::::-+-.:::::::::::::----+@##=-:-::::::::::::::..---::::::::::::::::...:::....::::....... 
.:::::::::::::::::::::::::::..:::::::::::::::::-:-%##+:::::::::::::::-:::::::::::::::::::::::::...::::...........
:::::::::::::::::::::::::::::::::::::::::::::::::-=##+::::::::::::::::.::::::::::::::::::::::::..:............... 
.:::::::::::::::::::::::::::::::::::::::::::::::::=##+::::::::::::::::::::::::::::::::.::::::.......:............ 
::::::::::::::::::::::::::::::::::::::::::::::::.*#@-.:::::::::::::::::::::::::..::..::::::::................. 
::::::::::::::::::::::::::::::::::::::::::::::::::*#@-.:::::::::::::::::::::::::::.::::::::...................... 
::::::::::::::::::::::::::::::::::::::::::::::::::+#@:.:.::::::::::::::::::::::::::::.::::::......::............. 
:--:::::::::::::::::::::::::::::::::::::::::::::::-@%:.:.::.....::::::::.::::::-:.::::::::::................. 
.:::::::::::::::::::::::::-%+:.:::::::::::::::::::-%=:::.:::::........:::::::.::::::--::::::.:.::................ 
...::::::::.:::::::::::::.....:::.:::::::::::::::::==:..:::::.....::...:::::.:::::::....::::..:...:::............ 
..:::...::::::::::-::::::::::::::::::::::::::::::::**:.::..:::::::...:..::::..::.::::::-:-..................... 

```

## Project identity

STAR-LabsOS is an independent operating-system project associated by name and branding with **S.T.A.R.-Labs — Symbolic Topological Arithmetic Relativity**. It is distinct from the mathematical research codebase.

The project targets Fedora 45 on x86_64 and aims to deliver a first-party Wayland compositor, desktop shell, branded greeter and installer, and reproducible live/installable media.

## Architecture

STAR-LabsOS v0.1 adopts **a truly bespoke Wayland compositor**. The compositor and shell are STAR-LabsOS-owned components. Hyprland, Mutter/GNOME and KWin/Plasma are reference points for behavior and capabilities, not compositor backends.

Smithay is the leading infrastructure candidate, subject to the proof-of-concept gate in [ADR-001](docs/adr/ADR-001-compositor-foundation.md).

## v0.1 targets

- Fedora 45 x86_64 live/installable ISO.
- Bespoke Wayland compositor and STAR-Labs desktop shell.
- Tiling and floating windows, keyboard-driven control, workspaces and scratchpad.
- Dock/panel, taskbar, launcher, system tray, notifications and theme switching.
- STAR-Labs-branded greeter and installer workflow.
- Scientific, Astronomy, Security and SageMath software profile.
- Python, JupyterLab, Git, developer and container tooling.
- NVIDIA driver and Steam installation as opt-in post-install workflows.
- Reproducible build inputs, manifests, hashes and qualification receipts.

The ISO size target is approximately 6–7 GB. The approximately 60-second installation target is a stretch goal to be measured, not a guarantee.

## Documentation

- [Specification freeze](SPEC_FREEZE_v0.1.md) — normative v0.1 product and requirements baseline.
- [Technical design](DESIGN.md) — system architecture and implementation plan.
- [ADR-001: compositor foundation](docs/adr/ADR-001-compositor-foundation.md) — proposed framework recommendation and proof-of-concept gates.

## Hardware qualification targets

- Acer Nitro 5 AN515-57-59EY — Intel Core i5 and NVIDIA GeForce GTX; exact GPU SKU to be recorded.
- iBUYPOWER desktop — AMD Ryzen 7 and NVIDIA GeForce RTX 3060 Ti Lite.

## Development status

This repository is at the specification and architecture stage. The documents define requirements and intended architecture; they do not claim that the compositor, greeter, installer or ISO has already been implemented or qualified.

The first engineering milestone is a nested compositor proof of concept, followed by direct DRM/KMS validation on physical hardware.

## Repository principles

- Preserve canonical branding assets and record hashes for derived assets.
- Keep package manifests and Fedora repository inputs explicit.
- Use established Fedora authentication, storage and installation primitives where appropriate.
- Keep privileged operations isolated and auditable.
- Back hardware and release claims with reproducible test receipts.

## License

The repository currently includes an Apache-2.0 license. Individual third-party dependencies and bundled assets retain their respective licenses and provenance.
