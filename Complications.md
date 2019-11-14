Different hardware configurations lead to different complications. The following hardware chart provides a complete overview of Mac system configurations and their expected compatibility. Be sure to look over your specific configuration to ensure there aren't any significant problems. If you are having trouble with terminology, first check out the nifty [glossary](./wiki/Glossary).

| Integrated GPU | Discrete GPU | External GPU | Dependency | Complications |
| :------------: | :----------: | :----------: | :--------: | :------------ |
| **Intel** | None | AMD | macOS Drivers | Some models may require plugging in the eGPU after boot. |
| **Intel** | None | NVIDIA | NVIDIA Web Drivers | Drivers need to be available for the running macOS version. |
| None | **NVIDIA** | AMD | macOS Drivers | Only internal monitor can be used. Apps can be accelerated using [set-eGPU.sh](https://github.com/mayankk2308/set-egpu). |
| None | **NVIDIA** | NVIDIA | NVIDIA Web Drivers | OpenCL/GL compute capabilities may be lost due to NVIDIA Web Drivers. |
| None | **AMD** | AMD | macOS Drivers | Native or like-native support without any significant complications. |
| None | **AMD** | NVIDIA | NVIDIA Web Drivers | Conflicting framebuffers may require hot-plugging eGPU and then logging out and in. |
| **Intel** | **NVIDIA** | AMD | macOS Drivers | Use [purge-nvda.sh](https://github.com/mayankk2308/purge-nvda) if you need external monitors over eGPU. |
| **Intel** | **NVIDIA** | NVIDIA | NVIDIA Web Drivers | Use [purge-nvda.sh](https://github.com/mayankk2308/purge-nvda) to resolve OpenCL/GL compute loss, and use this [boot procedure](https://egpu.io/forums/builds/mid-2014-macbook-pro-gt750m-gtx107016gbps-tb2-aorus-gaming-box-macos-10-13-6-mac_editor/). |
| **Intel** | **AMD** | AMD | macOS Drivers | Native or native-like support without any significant complications. |
| **Intel** | **AMD** | NVIDIA | NVIDIA Web Drivers | Slow/black screens  which may require switching **mux** to the iGPU or logging out and in after hot-plugging. |