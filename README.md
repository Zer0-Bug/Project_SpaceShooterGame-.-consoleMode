<h1 align="center">Space Shooter: High-Speed Console Engine</h1>

<p align="center">
  <a href="https://isocpp.org/">
    <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++">
  </a>
  <a href="https://learn.microsoft.com/en-us/windows/console/">
    <img src="https://img.shields.io/badge/Windows_API-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows API">
  </a>
  <a href="https://en.wikipedia.org/wiki/POSIX_Threads">
    <img src="https://img.shields.io/badge/Pthreads-Multithreading-blue?style=for-the-badge" alt="Pthreads">
  </a>
  <a href="https://en.wikipedia.org/wiki/ANSI_escape_code">
    <img src="https://img.shields.io/badge/ANSI-Escape_Codes-yellow?style=for-the-badge" alt="ANSI Escapes">
  </a>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  </a>
</p>

<p align="center">
  A high-performance <b>CLI-based Space Shooter</b> implemented in <b>C++</b>. Utilizing <b>Pthreads</b> for asynchronous input processing and <b>ANSI escape sequences</b> for flicker-free terminal rendering, this engine delivers a smooth arcade experience directly within the system console.
</p>

<p align="center">
  <a href="#technical-architecture">
    <img src="https://img.shields.io/badge/Architecture-222222?style=flat" />
  </a>
  <span> ° </span>
  <a href="#project-structure">
    <img src="https://img.shields.io/badge/Structure-222222?style=flat" />
  </a>
  <span> ° </span>
  <a href="#game-mechanics">
    <img src="https://img.shields.io/badge/Mechanics-222222?style=flat" />
  </a>
  <span> ° </span>
  <a href="#technical-specifications">
    <img src="https://img.shields.io/badge/Specs-222222?style=flat" />
  </a>
  <span> ° </span>
  <a href="#deployment--installation">
    <img src="https://img.shields.io/badge/Deploy-222222?style=flat" />
  </a>
</p>

---
<br>

<h2 align="center">Technical Architecture</h2>

The game engine is designed for maximum efficiency in a text-buffered environment, featuring a dual-thread execution model:

1.  **Multithreaded Input (Pthreads):** Decouples the user input (`getch`) from the main game loop, ensuring that the game physics and rendering continue to execute without waiting for keyboard hits.
2.  **ANSI Render Pipeline:** Uses a character buffer (`buff[5000]`) to build entire frames in memory before flushing them to the console using escape sequences (`\e[1;1H`), eliminating common terminal flicker.
3.  **Collision Engine:** Implements precise hit-box logic (`HitTest`) based on character coordinate intersections between the 3-line player craft and enemy entities.
4.  **Hardware Optimization:** Utilizes `SetConsoleCursorInfo` via the Windows API to hide the flickering hardware cursor, providing a clean graphical interface.

---
<br>

<h2 align="center">Project Structure</h2>

```
ArcadeSpaceShooter_Console/
├── LICENSE                                   # MIT License
├── README.md                                 # Project documentation
│
├── consoleMode/                              # Core Source & Project Files
│   ├── main.cpp                              # Multi-threaded Engine Logic
│   ├── SpaceShooter.cbp                      # Code::Blocks Project
│   └── bin/Debug/                            # Compiled binaries
│
└── Screenshots/                              # CLI Visual Preview Gallery
    ├── consoleMode_v1.png
    ├── consoleMode_v2.png
    └── ...
```

---
<br>

<h2 align="center">Game Mechanics</h2>

- **ASCII Entity Modeling**: Detailed multi-character sprite designs for both the player shuttle and enemy cruisers.
- **Asynchronous Movement**: Silky-smooth vertical transition and high-speed projectile firing.
- **Infinite Challenge**: Procedural enemy spawning with randomized vertical positioning.
- **Performance Controls**: Configurable `FIRERATE` and `SPEED` variables for manual difficulty calibration.
- **Hit-Box Precision**: Accurate detection across multiple character lines.

### Player Controls
<table align="center">
  <tr>
    <th align="center">Action</th>
    <th align="center">Key</th>
  </tr>
  <tr>
    <td align="center">Ascend</td>
    <td align="center"><b>W</b></td>
  </tr>
  <tr>
    <td align="center">Descend</td>
    <td align="center"><b>S</b></td>
  </tr>
  <tr>
    <td align="center">Fire Projectile</td>
    <td align="center"><b>Space</b></td>
  </tr>
  <tr>
    <td align="center">Quit Game</td>
    <td align="center"><b>Q</b></td>
  </tr>
</table>

---
<br>

<h2 align="center">Technical Specifications</h2>

<table align="center">
  <tr>
    <th align="center">Component</th>
    <th align="center">Specification</th>
  </tr>
  <tr>
    <td align="center"><b>Language</b></td>
    <td align="center">C++ (ISO Standard)</td>
  </tr>
  <tr>
    <td align="center"><b>Threading</b></td>
    <td align="center">POSIX Threads (pthread.h)</td>
  </tr>
  <tr>
    <td align="center"><b>Terminal Rendering</b></td>
    <td align="center">ANSI Escape Sequences</td>
  </tr>
  <tr>
    <td align="center"><b>Viewport</b></td>
    <td align="center">34 x 19 Character Matrix</td>
  </tr>
  <tr>
    <td align="center"><b>OS Target</b></td>
    <td align="center">Windows Console (WinAPI optimized)</td>
  </tr>
</table>

---
<br>

<h2 align="center">Deployment & Installation</h2>

### 1. Repository Acquisition
```bash
git clone https://github.com/Zer0-Bug/ArcadeSpaceShooter_Console.git
```
```bash
cd ArcadeSpaceShooter_Console
```

### 2. Compilation
The project supports compilation via any standard C++ compiler with thread support (e.g., MinGW/GCC).

**Via CLI (GCC):**
```bash
g++ consoleMode/main.cpp -o space-shooter -lpthread
```

**Via Code::Blocks:**
1. Open `consoleMode/SpaceShooter.cbp`.
2. Ensure the `pthreads` library is linked in Build Options.
3. Build and run (F9).

### 3. Execution
Simply run the compiled binary to start the game loop:
```bash
./space-shooter
```

---
<br>

<h2 align="center">Contribution</h2>

Contributions are always appreciated. Open-source projects grow through collaboration, and any improvement—whether a bug fix, new feature, documentation update, or suggestion—is valuable.

To contribute, please follow the steps below:

1. Fork the repository.
2. Create a new branch for your change:  
   `git checkout -b feature/your-feature-name`
3. Commit your changes with a clear and descriptive message:  
   `git commit -m "Add: brief description of the change"`
4. Push your branch to your fork:  
   `git push origin feature/your-feature-name`
5. Open a Pull Request describing the changes made.
<br>
All contributions are reviewed before being merged. Please ensure that your changes follow the existing code style and include relevant documentation or tests where applicable.

---
<br>
<p align="center">
  <a href="mailto:777eerol.exe@gmail.com">
    <img src="https://cdn.simpleicons.org/gmail/D14836" width="40" alt="Email">
  </a>
  <span> × </span>
  <a href="https://www.linkedin.com/in/eerolexe/">
    <img src="https://upload.wikimedia.org/wikipedia/commons/c/ca/LinkedIn_logo_initials.png"
         width="40"
         alt="LinkedIn">
  </a>
</p>

---

<p align="center" style="margin-top:10px; letter-spacing:4px;">
  ∞
</p>
