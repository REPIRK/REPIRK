![Arkadiy Vuta — Game systems, simulation and AI](assets/first-contact.svg)

I’m Arkadiy, a software developer based in Germany. I build games, Unreal Engine tools and desktop software.

**[Explore my interactive portfolio ↗](https://repirk.github.io/)**

### Inside the code

**Quoridor** &nbsp; · &nbsp; C# / WebAssembly &nbsp; · &nbsp; [Play in your browser ↗](https://repirk.github.io/quoridor/)<br>
[Board.cs](https://github.com/REPIRK/quoridor/blob/main/src/Quoridor.Core/Board.cs) fits a set of squares on the 9 × 9 board into one 128-bit integer. The engine can check whole groups of squares with bitwise operations.

**Kelvin** &nbsp; · &nbsp; Rust / Windows<br>
In [fans.rs](https://github.com/REPIRK/kelvin/blob/main/src/fans.rs), the controller learns how fast a laptop’s fans spin at each temperature. It builds a separate curve for each power mode.

**Modular Mechanics Toolkit** &nbsp; · &nbsp; Unreal Engine 5 / C++<br>
[The building component](https://github.com/REPIRK/Modular-Mechanics-Toolkit-UE5/blob/main/Private/SandboxBuildingComponent.cpp) finds compatible snap points without a grid. It tracks connections between pieces to check whether a structure still has support.

**Interior Mapping** &nbsp; · &nbsp; HLSL<br>
[The window shader](https://github.com/REPIRK/UE5-Interior-Mapping/blob/main/Shaders/ShadersInteriorMapping.hlsl) traces a ray into a virtual room behind a flat window. As the camera moves, the furniture and silhouettes shift at different depths.
