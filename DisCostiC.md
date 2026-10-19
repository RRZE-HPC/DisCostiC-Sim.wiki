<head></head><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="top"&gt;&lt;/a&gt;</p><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">DisCostiC: Distributed Cost in Cluster</h1><span style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-size: medium; float: none; display: inline !important;">&lt;a href="https://rrze-hpc.github.io/DisCostiC-Sim/doc/html/index.html"&gt; &lt;img alt="HTML Doxygen doc" src="https://img.shields.io/badge/HTML%20Doxygen%20Doc%20-Read%20now!-red" /&gt; &lt;/a&gt; &lt;a href="https://matrix.to/#/!OeNPngEkrqRRkBJjwz:gwaaf.rrze.fau.de?via=gwaaf.rrze.fau.de"&gt; &lt;img alt="Join the discussion on Matrix" src="https://img.shields.io/badge/Discussions%20%26%20Support-Chat%20now!-yellow" /&gt; &lt;/a&gt; &lt;a href="https://www.linkedin.com/in/ayeshaafzal-/" target="_parent"&gt; &lt;img alt="linkedin" src="https://i.stack.imgur.com/gVE0j.png" /&gt; &lt;/a&gt; &lt;a href="https://github.com/AyeshaAfzal91" target="_parent"&gt; &lt;img alt="" src="https://img.shields.io/github/stars/tanstack/react-table.svg?style=social&amp;label=Star" /&gt; &lt;/a&gt; &lt;a href="https://twitter.com/AyeshaHamad4" target="_parent"&gt; &lt;img alt="" src="https://img.shields.io/twitter/follow/AyeshaHamad4.svg?style=social&amp;label=Follow" /&gt; &lt;/a&gt; &lt;a href="https://doi.org/10.5281/zenodo.10606291"&gt; &lt;img alt="DisCostiC Zenodo release" src="https://zenodo.org/badge/DOI/10.5281/zenodo.10606291.svg" /&gt; &lt;/a&gt; &lt;a href="https://github.com/RRZE-HPC/DisCostiC-Sim/releases"&gt; &lt;img alt="GitHub Release" src="https://img.shields.io/badge/GitHub%20Release%20-See%20now!-purple" /&gt; &lt;/a&gt;</span><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><p>[!NOTE] This page mirrors the documentation of<span class="Apple-converted-space"> </span><strong>DisCostiC v2.0.0</strong><span class="Apple-converted-space"> </span>in the<span class="Apple-converted-space"> </span><a href="https://github.com/RRZE-HPC/DisCostiC-Sim">repository</a>. The API reference is on the<span class="Apple-converted-space"> </span><a href="https://rrze-hpc.github.io/DisCostiC-Sim/doc/html/index.html">Doxygen site</a>.</p></blockquote><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Table of Contents</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><a href="#description">💡 Description</a><ul><li><a href="#workflow">⚙️ Framework workflow</a></li><li><a href="#advantages">🖍 Advantages over existing tools</a></li></ul></li><li><a href="#compilation-and-build">:octocat: Compilation and build</a><ul><li><a href="#installation">⚡ Installation</a></li><li><a href="#configuration">⏱️ Configuration settings</a></li><li><a href="#compilation">🥅 Compilation</a></li><li><a href="#run">:green_circle: Run</a></li><li><a href="#clean">🔁 Clean and uninstall</a></li></ul></li><li><a href="#output">:signal_strength: DisCostiC output</a><ul><li><a href="#chrome">🌐 1. Web interface with Google Chrome browser (DMS file format)</a></li><li><a href="#vampir">📊 2. Graphical user interface with Vampir (OTF2 file format)</a></li><li><a href="#itac">📊 3. Graphical user interface with ITAC (STF file format)</a></li><li><a href="#stat">🗄️ 4. Statistical or log data</a></li></ul></li><li><a href="#cluster-configuration">💻 System model</a><ul><li><a href="#cluster">🔌 Cluster model</a></li><li><a href="#interconnect">🔌 Interconnect model</a></li><li><a href="#node">🔌 Node model</a></li><li><a href="#help">DisCostiC help</a></li></ul></li><li><a href="#automating-dsel-generation-through-static-analysis">👩‍💻 Automating DSEL generation through static analysis</a><ul><li><a href="#essential-routines">📝 Essential DisCostiC routines</a></li><li><a href="#DSEL">📝 Code blueprint as DisCostiC input</a></li><li><a href="#documentation">📝 Code documentation: suite of C++ data structures and enumerated types</a></li></ul></li><li><a href="#modes">🧭 Modes</a><ul><li><a href="#kernel-modes">📝 Kernel modes</a></li><li><a href="#collective-mode">📡 Collective mode</a></li><li><a href="#multi-kernel-mode">🧩 Multi-kernel mode</a></li><li><a href="#heterogeneous-mode">🖥️ Heterogeneous mode</a></li></ul></li><li><a href="#mpi-parallelized-implementation">🧐 MPI-parallelized DisCostiC implementation</a></li><li><a href="#machine-files">🛠️ Machine files: Running<span class="Apple-converted-space"> </span><code>likwid_bench_auto</code><span class="Apple-converted-space"> </span>via SLURM on Helma</a></li><li><a href="#demo">🧪 Validation demo</a></li><li><a href="#library-limitations">🚀 Planned features for further development</a></li><li><a href="#references">📚 References about the theory of potential application scenarios for DisCostiC</a></li><li><a href="#license">🔒 License</a></li><li><a href="#disclaimer">:warning: Disclaimer</a></li><li><a href="#acknowledgement">🔗 Acknowledgement</a></li><li><a href="#contact">📱Contact</a></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="description"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">💡 Description</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">DisCostiC is a<span class="Apple-converted-space"> </span><code>cross-architecture, resource-based parallel simulation framework</code><span class="Apple-converted-space"> </span>for predicting the performance of MPI programs on current and future HPC systems.✨</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">It schedules computation and communication from a C++ domain-specific embedded language (DSEL) and evaluates them with analytical models: Roofline and ECM for computation, and LogGP and Hockney for communication. Machine descriptions are YAML files. Network descriptions are numeric<span class="Apple-converted-space"> </span><code>.cfg</code><span class="Apple-converted-space"> </span>tables (latency, inverse bandwidth, eager limit, and LogGP parameters). The simulation does<span class="Apple-converted-space"> </span><strong>not</strong><span class="Apple-converted-space"> </span>run the full application on the target hardware.⭐</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The same DSEL covers MPI collective modeling, multi-kernel workflows, and optional heterogeneous clusters. Those placements are documented in<span class="Apple-converted-space"> </span><a href="#modes">Modes</a>.🌟</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The application blueprint uses concepts from modern C++ so domain experts can encode inter-process dependencies without taking on unknown effects from a particular machine.💥</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="workflow"&gt;&lt;/a&gt; ⚙️<span class="Apple-converted-space"> </span><strong>Framework workflow</strong>💬</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-diff">- Application model

    * Domain knowledge expressed in the DisCostiC DSEL: call dependencies, computation (data access, flop count), and communication (volume, mode, and protocol), including point-to-point, collectives, multi-kernel phases, and heterogeneous placements

- Analytic first-principle performance models

    * Computation models: Roofline and refined ECM models, including the memory-bandwidth bottleneck at chip level
    * Communication models: LogGP and Hockney (latency-bandwidth) for intra-chip, inter-chip, and inter-node scopes

- System models

    * YAML machine files and numeric network `.cfg` tables for the full topology: cores, chips, nodes, network interfaces, and clusters

+ DisCostiC combines all of them to simulate the runtime cost of distributed applications without executing the full application on the target hardware.
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="advantages"&gt;&lt;/a&gt; 🖍<span class="Apple-converted-space"> </span><strong>Advantages over existing tools</strong>💬</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-diff">- DSEL approach for creating an application blueprint

    * Inter-process dependencies, collectives, multi-kernel phases, and heterogeneous clusters, without introducing unknown consequences from the actual systems

- A full-scale first-principle-model-based simulator

    * Roofline/ECM and LogGP/Hockney across cores, chips, nodes, and networks

- Efficient speed

    * No intermediate application traces, unlike offline trace-driven tools
    * No requirement to execute the application on the host architecture

+ An open-source, low-entry simulator for model-based design-space exploration
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="compilation-and-build"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">:octocat: Compilation and build</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">First, use the following command to clone the git repository:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>git clone git@github.com:RRZE-HPC/DisCostiC-Sim.git &amp;&amp; cd DisCostiC-Sim
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="installation"&gt;&lt;/a&gt; ⚡<span class="Apple-converted-space"> </span><strong>Installation</strong>:thought_balloon:</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Before proceeding, make sure the environment is prepared for the compilation. The installation steps are listed below:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>module load python git intel intelmpi cmake itac vampir
conda create --name XYZ
conda activate XYZ
conda install pip 
cmake -DCMAKE_INSTALL_PREFIX=~/.local . &amp;&amp; make all install
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">One way to check the installation is to print the version and the help of the DisCostiC using<span class="Apple-converted-space"> </span><code>./discostic --version</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>./discostic --help</code>.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="configuration"&gt;&lt;/a&gt; ⏱️<span class="Apple-converted-space"> </span><strong>Configuration settings</strong>:thought_balloon:</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">The<span class="Apple-converted-space"> </span><a href="https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/test">test</a><span class="Apple-converted-space"> </span>folder holds one header per benchmark and kernel mode.<span class="Apple-converted-space"> </span><a href="https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/Run_Simulation.sh">Run_Simulation.sh</a><span class="Apple-converted-space"> </span>copies<span class="Apple-converted-space"> </span><code>test/&lt;benchmark_kernel&gt;.hpp</code><span class="Apple-converted-space"> </span>to<span class="Apple-converted-space"> </span><code>test/P2P.hpp</code>, so<span class="Apple-converted-space"> </span><code>benchmark_kernel</code><span class="Apple-converted-space"> </span>is the header name without<span class="Apple-converted-space"> </span><code>.hpp</code>. The shipped<span class="Apple-converted-space"> </span><a href="https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg">config.cfg</a><span class="Apple-converted-space"> </span>sets<span class="Apple-converted-space"> </span><code>benchmark_kernel = STREAM_COLLECTIVE</code>. Examples of headers:</p>
Header name (benchmark_kernel) | Description
-- | --
STREAM_COLLECTIVE | STREAM compute plus an MPI collective
STREAM_FILE, STREAM_LBL, STREAM_SRC, STREAM_COMP | STREAM triad in one kernel mode
HEAT_FILE | Two-dimensional five-point Jacobi kernel
SOR_LBL | Gauss-Seidel successive over-relaxation
HEATHEAT_FILE, HEATSOR_FILE, HEATDIVIDE_FILE | Back-to-back kernels
TWOKERNEL, PITRIADFILE, PITRIADLBL, RTOF4 | Multi-kernel workflows
HPCG | High Performance Conjugate Gradient

<h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Adding a kernel demo</h3><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Create<span class="Apple-converted-space"> </span><code>demo/&lt;N_kernel&gt;/</code><span class="Apple-converted-space"> </span>next to the existing demos, using the next free number.</li><li>Keep scripts, configs, and benchmarks inside that demo.</li><li>Add<span class="Apple-converted-space"> </span><code>&lt;N_kernel&gt;/README.md</code><span class="Apple-converted-space"> </span>and link it from the table above.</li></ol><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="library-limitations"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🚀 Planned features for further development</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li>Threading model beyond message passing</li><li>Networking-level contention model</li><li>Energy consumption model</li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="references"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📚 References about the theory of potential application scenarios for DisCostiC</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">[1]: A. Afzal et al.: Propagation and Decay of Injected One-Off Delays on Clusters: A Case Study.<span class="Apple-converted-space"> </span><a href="https://doi.org/10.1109/CLUSTER.2019.8890995">DOI:10.1109/CLUSTER.2019.8890995</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">[2]: A. Afzal et al.: Desynchronization and Wave Pattern Formation in MPI-Parallel and Hybrid Memory-Bound Programs.<span class="Apple-converted-space"> </span><a href="https://doi.org/10.1007/978-3-030-50743-5_20">DOI:10.1007/978-3-030-50743-5_20</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">[3]: A. Afzal et al.: Analytic Modeling of Idle Waves in Parallel Programs: Communication, Cluster Topology, and Noise Impact.<span class="Apple-converted-space"> </span><a href="https://doi.org/10.1007/978-3-030-78713-4_19">DOI:10.1007/978-3-030-78713-4_19</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">[4]: A. Afzal et al.: The Role of Idle Waves, Desynchronization, and Bottleneck Evasion in the Performance of Parallel Programs.<span class="Apple-converted-space"> </span><a href="https://doi.org/10.1109/TPDS.2022.3221085">DOI:10.1109/TPDS.2022.3221085</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">[5]: A. Afzal et al.: Analytic performance model for parallel overlapping memory-bound kernels.<span class="Apple-converted-space"> </span><a href="https://doi.org/10.1002/cpe.6816">DOI:10.1002/cpe.6816</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">[6]: A. Afzal et al.: Exploring Techniques for the Analysis of Spontaneous Asynchronicity in MPI-Parallel Applications.<span class="Apple-converted-space"> </span><a href="https://doi.org/10.1007/978-3-031-30442-2_12">DOI:10.1007/978-3-031-30442-2_12</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">[7]: A. Afzal et al.: Making applications faster by asynchronous execution: Slowing down processes or relaxing MPI collectives.<span class="Apple-converted-space"> </span><a href="https://10.0.3.248/j.future.2023.06.017">DOI:10.1016/j.future.2023.06.017</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="license"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🔒 License</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><a href="https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/LICENSE">AGPL-3.0</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="disclaimer"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">:warning: Disclaimer</h2><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><p>[!NOTE] A note to the reader: Please report any bugs to the issue tracker or contact<span class="Apple-converted-space"> </span><a href="mailto:ayesha.afzal@fau.de">ayesha.afzal@fau.de</a>.</p></blockquote><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="acknowledgement"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🔗 Acknowledgement</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This work is funded by the<span class="Apple-converted-space"> </span><strong><a href="https://www.mod4comp.de/">DFG MOD4COMP RESEARCH UNIT</a></strong><span class="Apple-converted-space"> </span>"Holistic Energy and Performance Modeling for Sustainable Computing".</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">&lt;a name="contact"&gt;&lt;/a&gt;</p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📱Contact</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><a href="https://github.com/AyeshaAfzal91">&lt;img src="https://github.com/AyeshaAfzal91.png?size=115" width=115&gt;&lt;br&gt;&lt;sub&gt;@AyeshaAfzal91&lt;/sub&gt;</a><span class="Apple-converted-space"> </span>&lt;br&gt;&lt;br&gt;<a href="https://hpc.fau.de/faudir/ayesha-afzal">Ayesha Afzal</a>, Erlangen National High Performance Computing Center (NHR@FAU)</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">mailto:<span class="Apple-converted-space"> </span><a href="mailto:ayesha.afzal@fau.de">ayesha.afzal@fau.de</a></p><a name="top"></a>
# DisCostiC: Distributed Cost in Cluster

<a href="https://rrze-hpc.github.io/DisCostiC-Sim/doc/html/index.html">
  <img alt="HTML Doxygen doc" src="https://img.shields.io/badge/HTML%20Doxygen%20Doc%20-Read%20now!-red" />
</a>
<a href="https://matrix.to/#/!OeNPngEkrqRRkBJjwz:gwaaf.rrze.fau.de?via=gwaaf.rrze.fau.de">
  <img alt="Join the discussion on Matrix" src="https://img.shields.io/badge/Discussions%20%26%20Support-Chat%20now!-yellow" />
</a>
<a href="https://www.linkedin.com/in/ayeshaafzal-/" target="_parent">
  <img alt="linkedin" src="https://i.stack.imgur.com/gVE0j.png" />
</a>
<a href="https://github.com/AyeshaAfzal91" target="_parent">
  <img alt="" src="https://img.shields.io/github/stars/tanstack/react-table.svg?style=social&label=Star" />
</a>
<a href="https://twitter.com/AyeshaHamad4" target="_parent">
  <img alt="" src="https://img.shields.io/twitter/follow/AyeshaHamad4.svg?style=social&label=Follow" />
</a>
<a href="https://doi.org/10.5281/zenodo.10606291">
  <img alt="DisCostiC Zenodo release" src="https://zenodo.org/badge/DOI/10.5281/zenodo.10606291.svg" />
</a>
<a href="https://github.com/RRZE-HPC/DisCostiC-Sim/releases">
  <img alt="GitHub Release" src="https://img.shields.io/badge/GitHub%20Release%20-See%20now!-purple" />
</a>

> [!NOTE]
> This page mirrors the documentation of **DisCostiC v2.0.0** in the [[repository](https://github.com/RRZE-HPC/DisCostiC-Sim)](https://github.com/RRZE-HPC/DisCostiC-Sim). The API reference is on the [[Doxygen site](https://rrze-hpc.github.io/DisCostiC-Sim/doc/html/index.html)](https://rrze-hpc.github.io/DisCostiC-Sim/doc/html/index.html).

## Table of Contents

  * [[💡 Description](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#description)](#description)
    * [[⚙️ Framework workflow](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#workflow)](#workflow)
    * [[🖍 Advantages over existing tools](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#advantages)](#advantages)
  * [[:octocat: Compilation and build](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#compilation-and-build)](#compilation-and-build)
    * [[⚡ Installation](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#installation)](#installation)
    * [[⏱️ Configuration settings](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#configuration)](#configuration)
    * [[🥅 Compilation](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#compilation)](#compilation)
    * [[:green_circle: Run](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#run)](#run)
    * [[🔁 Clean and uninstall](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#clean)](#clean)
  * [[:signal_strength: DisCostiC output](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#output)](#output)
    * [[🌐 1. Web interface with Google Chrome browser (DMS file format)](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#chrome)](#chrome)
    * [[📊 2. Graphical user interface with Vampir (OTF2 file format)](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#vampir)](#vampir)
    * [[📊 3. Graphical user interface with ITAC (STF file format)](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#itac)](#itac)
    * [[🗄️ 4. Statistical or log data](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#stat)](#stat)
  * [[💻 System model](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#cluster-configuration)](#cluster-configuration)
    * [[🔌 Cluster model](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#cluster)](#cluster)
    * [[🔌 Interconnect model](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#interconnect)](#interconnect)
    * [[🔌 Node model](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#node)](#node)
    * [[DisCostiC help](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#help)](#help)
  * [[👩‍💻 Automating DSEL generation through static analysis](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#automating-dsel-generation-through-static-analysis)](#automating-dsel-generation-through-static-analysis)
    * [[📝 Essential DisCostiC routines](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#essential-routines)](#essential-routines)
    * [[📝 Code blueprint as DisCostiC input](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#DSEL)](#DSEL)
    * [[📝 Code documentation: suite of C++ data structures and enumerated types](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#documentation)](#documentation)
  * [[🧭 Modes](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#modes)](#modes)
    * [[📝 Kernel modes](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#kernel-modes)](#kernel-modes)
    * [[📡 Collective mode](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#collective-mode)](#collective-mode)
    * [[🧩 Multi-kernel mode](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#multi-kernel-mode)](#multi-kernel-mode)
    * [[🖥️ Heterogeneous mode](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#heterogeneous-mode)](#heterogeneous-mode)
  * [[🧐 MPI-parallelized DisCostiC implementation](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#mpi-parallelized-implementation)](#mpi-parallelized-implementation)
  * [🛠️ Machine files: Running `likwid_bench_auto` via SLURM on Helma](#machine-files)
  * [[🧪 Validation demo](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#demo)](#demo)
  * [[🚀 Planned features for further development](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#library-limitations)](#library-limitations)
  * [[📚 References about the theory of potential application scenarios for DisCostiC](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#references)](#references)
  * [[🔒 License](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#license)](#license)
  * [[:warning: Disclaimer](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#disclaimer)](#disclaimer)
  * [[🔗 Acknowledgement](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#acknowledgement)](#acknowledgement)
  * [[📱Contact](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#contact)](#contact)

<a name="description"></a>
## 💡 Description

DisCostiC is a `cross-architecture, resource-based parallel simulation framework` for predicting the performance of MPI programs on current and future HPC systems.✨

It schedules computation and communication from a C++ domain-specific embedded language (DSEL) and evaluates them with analytical models: Roofline and ECM for computation, and LogGP and Hockney for communication. Machine descriptions are YAML files. Network descriptions are numeric `.cfg` tables (latency, inverse bandwidth, eager limit, and LogGP parameters). The simulation does **not** run the full application on the target hardware.⭐

The same DSEL covers MPI collective modeling, multi-kernel workflows, and optional heterogeneous clusters. Those placements are documented in [[Modes](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#modes)](#modes).🌟

The application blueprint uses concepts from modern C++ so domain experts can encode inter-process dependencies without taking on unknown effects from a particular machine.💥


<a name="workflow"></a>
⚙️ **Framework workflow**💬

```diff
- Application model

    * Domain knowledge expressed in the DisCostiC DSEL: call dependencies, computation (data access, flop count), and communication (volume, mode, and protocol), including point-to-point, collectives, multi-kernel phases, and heterogeneous placements

- Analytic first-principle performance models

    * Computation models: Roofline and refined ECM models, including the memory-bandwidth bottleneck at chip level
    * Communication models: LogGP and Hockney (latency-bandwidth) for intra-chip, inter-chip, and inter-node scopes

- System models

    * YAML machine files and numeric network `.cfg` tables for the full topology: cores, chips, nodes, network interfaces, and clusters

+ DisCostiC combines all of them to simulate the runtime cost of distributed applications without executing the full application on the target hardware.
```

<a name="advantages"></a>
🖍 **Advantages over existing tools**💬

```diff
- DSEL approach for creating an application blueprint

    * Inter-process dependencies, collectives, multi-kernel phases, and heterogeneous clusters, without introducing unknown consequences from the actual systems

- A full-scale first-principle-model-based simulator

    * Roofline/ECM and LogGP/Hockney across cores, chips, nodes, and networks

- Efficient speed

    * No intermediate application traces, unlike offline trace-driven tools
    * No requirement to execute the application on the host architecture

+ An open-source, low-entry simulator for model-based design-space exploration
```


<a name="compilation-and-build"></a>
## :octocat: Compilation and build

First, use the following command to clone the git repository:

```
git clone git@github.com:RRZE-HPC/DisCostiC-Sim.git && cd DisCostiC-Sim
```

<a name="installation"></a>
⚡ **Installation**:thought_balloon:

Before proceeding, make sure the environment is prepared for the compilation.
The installation steps are listed below:
```
module load python git intel intelmpi cmake itac vampir
conda create --name XYZ
conda activate XYZ
conda install pip 
cmake -DCMAKE_INSTALL_PREFIX=~/.local . && make all install
```
One way to check the installation is to print the version and the help of the DisCostiC using `./discostic --version` and `./discostic --help`.

<a name="configuration"></a>
⏱️ **Configuration settings**:thought_balloon:

The [[test](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/test)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/test) folder holds one header per benchmark and kernel mode. [[Run_Simulation.sh](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/Run_Simulation.sh)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/Run_Simulation.sh) copies `test/<benchmark_kernel>.hpp` to `test/P2P.hpp`, so `benchmark_kernel` is the header name without `.hpp`. The shipped [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) sets `benchmark_kernel = STREAM_COLLECTIVE`. Examples of headers:

| Header name (`benchmark_kernel`) | Description |
| --------------------- | ------------- |
| `STREAM_COLLECTIVE` | STREAM compute plus an MPI collective |
| `STREAM_FILE`, `STREAM_LBL`, `STREAM_SRC`, `STREAM_COMP` | STREAM triad in one kernel mode |
| `HEAT_FILE` | Two-dimensional five-point Jacobi kernel |
| `SOR_LBL` | Gauss-Seidel successive over-relaxation |
| `HEATHEAT_FILE`, `HEATSOR_FILE`, `HEATDIVIDE_FILE` | Back-to-back kernels |
| `TWOKERNEL`, `PITRIADFILE`, `PITRIADLBL`, `RTOF4` | Multi-kernel workflows |
| `HPCG` | High Performance Conjugate Gradient |


`kernel_mode` changes how the kernel time is obtained. `FILE` and `SRC` run [[Kerncraft](https://github.com/RRZE-HPC/kerncraft)](https://github.com/RRZE-HPC/kerncraft). `LBL` and `COMP` use recorded ECM numbers and do not. Further `Exec` strings are in [[Essential DisCostiC routines](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#essential-routines)](#essential-routines). Modes other than these four are in [[Modes](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#modes)](#modes).

| `kernel_mode`                 | Integrated tool | Description |
| --------------------- | ------------- | ------------- |
| `COMP`          |   no external tool integrated |  This directly embeds the single-core pre-recorded ECM performance model data of the computational kernel into the simulator. |
| `LBL`           |   no external tool integrated |  This reads the pre-recorded ECM performance model data for the computational kernel from an external file located at [[nodelevel/configs](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/configs)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/configs) folder. |
| `SRC`           |   [[Kerncraft](https://github.com/RRZE-HPC/kerncraft)](https://github.com/RRZE-HPC/kerncraft) integrated      |  This directly embeds the source code of the computational kernel into the simulator. |
| `FILE`          |   [[Kerncraft](https://github.com/RRZE-HPC/kerncraft)](https://github.com/RRZE-HPC/kerncraft) integrated      |  This reads the source code for the computational kernel from an external file located at [[nodelevel/kernels](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/kernels)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/kernels) folder. |

Some `*_LBL.hpp` headers read `message_size` from [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) and use it as the byte count of the point-to-point exchange. `step_size`, `direction`, and `periodic` are not read by the headers on this tree.

The shipped [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) selects the header with `benchmark_kernel`. `FILE` and `SRC` headers run Kerncraft. `LBL` and `COMP` headers use recorded ECM numbers. The keys `./discostic --help` actually prints are listed in [[DisCostiC help](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#help)](#help).

<a name="compilation"></a>
🥅 **Compilation**:thought_balloon:

The compilation offers the following choices to enable the output report's data format generation and to enable the tracing of the simulator's own implementation. An executable will be generated after compilation. 

| Command                  | Description |
| --------------------- | ------------- |
| `make`          | This enables JSON data format without ITAC profiling of simulator implementation. |
| `make otf2`          | This enables both JSON and OTF2 data format without ITAC profiling of simulator implementation. |
| `make trace_MPI`          | This enables JSON data format and the standard ITAC tracing mode of simulator implementation with the information about MPI call functions (enabled flag: `-trace`). |
| `make trace_all`               | This enables JSON data format and the verbose ITAC tracing mode of simulator implementation with the information on both user-defined and MPI call functions (enabled flag: `-trace -tcollect`). |

`make stf` does not rebuild the executable. It converts the modeled-application ITAC file `DisCosTiC.avt` to `DisCosTiC.single.stf`. See [[ITAC output](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#itac)](#itac).


<a name="run"></a>
:green_circle: **Run**:thought_balloon:

[[Run_Simulation.sh](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/Run_Simulation.sh)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/Run_Simulation.sh) reads [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) in place and launches `number_of_processes + 1` ranks on Fritz (`singlenode`). Submit it from the repository root. The allocation must be at least that many tasks.

| Command                  | Description |
| --------------------- | ------------- |
| `sbatch Run_Simulation.sh`          | This runs the simulation described by the current `config.cfg`. |

<a name="clean"></a>
🔁 **Clean and uninstall**:thought_balloon:

| Command                  | Description |
| --------------------- | ------------- |
| `make clear`            |   This cleans up the working directory by removing all unnecessary DisCostiC files, such as *.dms, *.otf, *.csv files. |
| `make uninstall`        |   This uninstalls the DisCostiC framework, including installed files and CMake-specific files. |


<a name="output"></a>
## :signal_strength: DisCostiC output

<a name="chrome"></a>
🌐 **1. Web interface with Google Chrome browser (DMS file format)**:speech_balloon:

Upon completion of the run, the controller rank merges the per-rank Chrome traces into `<chromevizfilename>.dms`. The prefix comes from `chromevizfilename` in [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) (the shipped file uses `DisCosTiC`).
The `.dms` file is a [[Chrome trace JSON document](https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/edit)](https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/edit).
Load it in Google Chrome with:

```
chrome://tracing
```

<a name="vampir"></a>
📊 **2. Graphical user interface with Vampir (OTF2 file format)**:speech_balloon:

`make otf2` runs `python visualization/chrome2otf2.py -i DisCosTiC.dms -o DisCosTiC -c`. That writes an [[OTF2](https://perftools.pages.jsc.fz-juelich.de/cicd/otf2/tags/otf2-3.0.2/html/)](https://perftools.pages.jsc.fz-juelich.de/cicd/otf2/tags/otf2-3.0.2/html/) archive in the `DisCosTiC` directory (`DisCosTiC/traces.otf2`). Open a small trace in [[Vampir](https://vampir.eu/)](https://vampir.eu) with:

```
vampir DisCosTiC/traces.otf2
```

<a name="itac"></a>
📊 **3. Graphical user interface with ITAC (STF file format)**:speech_balloon:

Two different ITAC products exist.

The modeled application is traced inside the simulator when `USE_ITACVIZ` is enabled. Rank files are merged to `DisCosTiC.avt`. `make stf` runs [[visualization/convert_itac_stf.sh](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/visualization/convert_itac_stf.sh)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/visualization/convert_itac_stf.sh) on that file and writes `DisCosTiC.single.stf`.

Separately, `make trace_MPI` or `make trace_all` rebuilds the simulator with Intel `-trace` so ITAC can record the simulator process itself. There is no separate launch script for that trace. Open the resulting STF file in [[Intel Trace Analyzer](https://www.intel.com/content/www/us/en/developer/tools/oneapi/trace-analyzer.html)](https://www.intel.com/content/www/us/en/developer/tools/oneapi/trace-analyzer.html).

<a name="stat"></a>
🗄️ **4. Statistical or log data**:thought_balloon:

With `Verbose = 1` in [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg), DisCostiC prints per-rank runtimes and the computation and communication model parameters. The listing below is an example of that log. The current binary prints `Version : v2.0.0 (Second release)`.

```text
    ----------------------------------------------------------------
        DisCostiC
        ----------------------------------------------------------------
        Full form: Distributed Cost in Cluster
        Version: v1.0.0
        Timestamp: Tue Jan 20 11:16:42 2024
        Author: Ayesha Afzal <ayesha.afzal@fau.de>
        Copyright: © 2024 HPC, FAU Erlangen-Nuremberg. All rights reserved

        HEAT program in FILE mode of kernel is simulated for 100000 iterations and 72 processes

        ----------------------------------------------------------------
        COMPUTATIONAL PERFORMANCE MODEL
        ----------------------------------------------------------------
        Code simulating on IcelakeSP_Platinum-8360Y chip of cores: {1 , 2 , 3 , 4 , 5 , 6 , 7 , 8 , 9 , 10 , 11 , 12 , 13 , 14 , 15 , 16 , 17 , 18 , 19 , 20 , 21 , 22 , 23 , 24 , 25 , 26 , 27 , 28 , 29 , 30 , 31 , 32 , 33 , 34 , 35 , 36 }
        Single-precision maximum chip performance [GF/s]: {614.4 , 1228.8 , 1843.2 , 2457.6 , 3072 , 3686.4 , 4300.8 , 4915.2 , 5529.6 , 6144 , 6758.4 , 7372.8 , 7987.2 , 8601.6 , 9216 , 9830.4 , 10444.8 , 11059.2 , 11673.6 , 12288 , 12902.4 , 13516.8 , 14131.2 , 14745.6 , 15360 , 15974.4 , 16588.8 , 17203.2 , 17817.6 , 18432 , 19046.4 , 19660.8 , 20275.2 , 20889.6 , 21504 , 22118.4 }
        Double-precision maximum chip performance [GF/s]: {307.2 , 614.4 , 921.6 , 1228.8 , 1536 , 1843.2 , 2150.4 , 2457.6 , 2764.8 , 3072 , 3379.2 , 3686.4 , 3993.6 , 4300.8 , 4608 , 4915.2 , 5222.4 , 5529.6 , 5836.8 , 6144 , 6451.2 , 6758.4 , 7065.6 , 7372.8 , 7680 , 7987.2 , 8294.4 , 8601.6 , 8908.8 , 9216 , 9523.2 , 9830.4 , 10137.6 , 10444.8 , 10752 , 11059.2 }

        ----------------------------------------------------------------
        COMMUNICATION PERFORMANCE MODEL
        ----------------------------------------------------------------
        Code simulating on InfiniBand with IntelMPI library
        Hockney model parameters (intra chip): 41185.7 [ns] latency, 0.079065 [s/GB] inverse bandwidth 
        Hockney model parameters (inter chip): 64567.6 [ns] latency, 0.124122 [s/GB] inverse bandwidth 
        Hockney model parameters (inter node): 47628.7 [ns] latency, 0.091516 [s/GB] inverse bandwidth 
        Hockney model parameters (inter cluster): 47628.7 [ns] latency, 0.091516 [s/GB] inverse bandwidth 
        LogGP model additional parameters (intra chip): 24429.9 [ns] o, 199.008 [ns] g, 0.065 [ns] O
        LogGP model additional parameters (inter chip): 39748.3 [ns] o, 338.249 [ns] g, 0.085 [ns] O
        LogGP model additional parameters (inter node): 47938.9 [ns] o, 4980.51 [ns] g, 0.084 [ns] O
        LogGP model additional parameters (inter cluster): 47938.9 [ns] o, 4980.51 [ns] g, 0.084 [ns] O
        Eager threshold: 65535 bytes

        ----------------------------------------------------------------
        Simulation runtime in DisCosTiC: 15.7239 [s]
        ----------------------------------------------------------------

        ----------------------------------------------------------------
        FULL APPLICATION PERFORMANCE (for all MPI processes)
        rank                         runtime [s]
        ----------------------------------------------------------------
        0                              2154.83
        1                              2154.83
        .                              .......
        .                              .......
        .                              .......
        71                             2154.67
        ----------------------------------------------------------------
```


<a name="cluster-configuration"></a>
## 💻 System model

The system parameters, either hypothetical or actual, can be tuned by editing the [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) file available in the current directory.
Machine descriptions are YAML files in [[machine files](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/machine-files)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/machine-files). Network descriptions are numeric `.cfg` tables in [[network files](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/network-files)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/network-files).

<a name="cluster"></a>
🔌 **Cluster model**:thought_balloon:

The resource allocation, intercluster characteristics, and runtime modalities are all included in the cluster model.

| Metadata information                  | Description |
| --------------------- | ------------- |
| `task_per_node` | Number of processes placed on one node |
| `number_of_processes` | Number of simulated processes. Launch the simulator with this count plus one. |
| `number_of_timesteps` | Number of iterations. `collective_mode = 1` forces this to one. |
| `heteregeneous` | Second system (0: off, 1: primary plus secondary processes). Documented in [[Heterogeneous mode](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#heterogeneous-mode)](#heterogeneous-mode). |
| `dim_x, dim_y, dim_z` | Problem size. High-dimensional parameters are ignored for low-dimensional problems. |

<a name="interconnect"></a>
🔌 **Interconnect model**:thought_balloon:

Each network file is one scope (intra-chip, inter-chip, inter-node, or inter-cluster). A row is `number_of_simultaneous_process, msg_size_in_bytes, latency_in_ns, inverse_bandwidth, comm_eagerlimit_in_bytes, G_in_ns, comm_o_in_ns, comm_g_in_ns, comm_O_in_ns`. [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) selects the model with `comm_model` (0: LogGP, 1: Hockney) and the WaitIO mode with `waitio_mode` (`socket`, `file`, or `hybrid`).

| Column | Meaning |
| --------------------- | ------------- |
| `latency_in_ns` | Latency parameter L, in nanoseconds |
| `inverse_bandwidth` | Inverse bandwidth, GB/s interpreted as bytes per nanosecond |
| `comm_eagerlimit_in_bytes` | Message size at which the model switches from eager to rendezvous |
| `comm_o_in_ns`, `comm_g_in_ns`, `comm_O_in_ns` | LogGP overhead, gap, and per-byte overhead |

The [[network files](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/network-files)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/network-files) shipped in this tree are:

| Network file | Scope |
| --------------------- | ------------- |
| [[A64FX_interchip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_interchip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_interchip.cfg) | A64FX inter-chip |
| [[A64FX_internode.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_internode.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_internode.cfg) | A64FX inter-node |
| [[A64FX_intrachip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_intrachip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_intrachip.cfg) | A64FX intra-chip |
| [[A64FX_waitio_socket_interchip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_waitio_socket_interchip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_waitio_socket_interchip.cfg) | A64FX WaitIO socket inter-chip |
| [[A64FX_waitio_socket_internode.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_waitio_socket_internode.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_waitio_socket_internode.cfg) | A64FX WaitIO socket inter-node |
| [[A64FX_waitio_socket_intrachip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_waitio_socket_intrachip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/A64FX_waitio_socket_intrachip.cfg) | A64FX WaitIO socket intra-chip |
| [[BroadwellEP_E5-2630v4_interchip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/BroadwellEP_E5-2630v4_interchip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/BroadwellEP_E5-2630v4_interchip.cfg) | Broadwell EP E5-2630 v4 inter-chip |
| [[BroadwellEP_E5-2630v4_internode.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/BroadwellEP_E5-2630v4_internode.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/BroadwellEP_E5-2630v4_internode.cfg) | Broadwell EP E5-2630 v4 inter-node |
| [[BroadwellEP_E5-2630v4_intrachip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/BroadwellEP_E5-2630v4_intrachip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/BroadwellEP_E5-2630v4_intrachip.cfg) | Broadwell EP E5-2630 v4 intra-chip |
| [[IcelakeSP_Platinum-8360Y_interchip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_interchip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_interchip.cfg) | Ice Lake SP Platinum 8360Y inter-chip |
| [[IcelakeSP_Platinum-8360Y_internode.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_internode.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_internode.cfg) | Ice Lake SP Platinum 8360Y inter-node |
| [[IcelakeSP_Platinum-8360Y_intrachip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_intrachip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_intrachip.cfg) | Ice Lake SP Platinum 8360Y intra-chip |
| [[IcelakeSP_Platinum-8360Y_waitio_socket_interchip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_waitio_socket_interchip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_waitio_socket_interchip.cfg) | Ice Lake SP Platinum 8360Y WaitIO socket inter-chip |
| [[IcelakeSP_Platinum-8360Y_waitio_socket_internode.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_waitio_socket_internode.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_waitio_socket_internode.cfg) | Ice Lake SP Platinum 8360Y WaitIO socket inter-node |
| [[IcelakeSP_Platinum-8360Y_waitio_socket_intrachip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_waitio_socket_intrachip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/IcelakeSP_Platinum-8360Y_waitio_socket_intrachip.cfg) | Ice Lake SP Platinum 8360Y WaitIO socket intra-chip |
| [[SapphireRapids_Platinum-8470_interchip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/SapphireRapids_Platinum-8470_interchip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/SapphireRapids_Platinum-8470_interchip.cfg) | Sapphire Rapids Platinum 8470 inter-chip |
| [[SapphireRapids_Platinum-8470_internode.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/SapphireRapids_Platinum-8470_internode.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/SapphireRapids_Platinum-8470_internode.cfg) | Sapphire Rapids Platinum 8470 inter-node |
| [[SapphireRapids_Platinum-8470_intrachip.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/SapphireRapids_Platinum-8470_intrachip.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/SapphireRapids_Platinum-8470_intrachip.cfg) | Sapphire Rapids Platinum 8470 intra-chip |
| [[waitio_socket_intercluster.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/waitio_socket_intercluster.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/network-files/waitio_socket_intercluster.cfg) | WaitIO socket inter-cluster |


<a name="node"></a>
🔌 **Node model**:thought_balloon:

The machine files in YAML format, the selection of compiler settings and the performance model of computation are included in the node model.

| Metadata information                  | Description | 
| --------------------- | ------------- | 
| `name`                                      | Name of the YAML formatted processor file | 
| `sockets_per_node`                          | Number of sockets in one node | 
| `ccNUMA_domains_per_socket`                 | Number of ccNUMA domains in one socket | 
| `cores_per_ccNUMA_domain`                   | Number of cores in one ccNUMA domain | 
| `FP_instructions_per_cycle`					| Floating point instructions (ADD, MUL) per cycle | 
| `FP_operations_per_instruction_(SP/DP)`		| Single or double precision floating point operations per instruction | 
| `clock_frequency`							| Clock frequency in GHz | 
| `memory_bandwidth`							| Memory bandwidth in GB/s | 
| `compiler-flags`                            | STD and SIMD optimizations of the compiler | 
| `pmodel`                                | Performance model for computation (Roofline, ECM) | 

For illustration, a few examples of available [[machine files](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/machine-files)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/machine-files) are given below:

| Machine files (YAML format)                 | Description | 
| --------------------- | ------------- | 
| [[A64FX](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/A64FX.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/A64FX.yml)           |       48 core Fujitsu A64FX FX1000 CPU @ 1.8 GHz   | 
| [[IcelakeSP_Platinum-8360Y](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/IcelakeSP_Platinum-8360Y.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/IcelakeSP_Platinum-8360Y.yml)          |      36 core Intel(R) Xeon(R) Icelake SP Platinum 8360Y CPU @ 2.4 GHz         | 
| [[CascadelakeSP_Gold-6248_SNC](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/CascadelakeSP_Gold-6248_SNC.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/CascadelakeSP_Gold-6248_SNC.yml)           |   20 core Intel(R) Xeon(R) Cascadelake SP Gold 6248 CPU @ 2.5 GHz      | 
| [[SkylakeSP_Gold-5122](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Gold-5122.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Gold-5122.yml)           |       4 core Intel(R) Xeon(R) Skylake SP Gold 5122 CPU @ 3.6 GHz  |  
| [[SkylakeSP_Gold-6148](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Gold-6148.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Gold-6148.yml)           |       20 core Intel(R) Xeon(R) Skylake SP Gold 6148 CPU @ 2.4 GHz  | 
| [[SkylakeSP_Gold-6148_SNC](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Gold-6148_SNC.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Gold-6148_SNC.yml)           |    20 core Intel(R) Xeon(R) Skylake SP Gold 6148 CPU with SNC enabled @ 2.4 GHz   |   
| [[SkylakeSP_Platinum-8147](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Platinum-8147_2.7GHz.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SkylakeSP_Platinum-8147_2.7GHz.yml)           |      24 core Intel(R) Xeon(R) Skylake SP Platinum 8174 CPU @ 3.1 GHz (2.7 GHz used)     | 
| [[BroadwellEP_E5-2630v4](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/BroadwellEP_E5-2630v4.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/BroadwellEP_E5-2630v4.yml) | 10 cores/socket Intel Xeon E5-2630 v4 @ 2.20 GHz |
| [[SapphireRapids_Platinum-8470](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SapphireRapids_Platinum-8470.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SapphireRapids_Platinum-8470.yml) | 52 cores/socket Intel Xeon Platinum 8470 @ 2.00 GHz |
| [[ARMv8_ThunderX2-CN9980](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/ARMv8_ThunderX2-CN9980.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/ARMv8_ThunderX2-CN9980.yml) | 32 cores/socket ThunderX2 CN9980; clock in the file depends on SKU (2.0-2.5 GHz) |
| [[Zen5_EPYC-9965](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen5_EPYC-9965.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen5_EPYC-9965.yml) | 192 cores/socket AMD EPYC 9965 @ 2.03 GHz |
| [[Zen2_EPYC-7452](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen2_EPYC-7452.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen2_EPYC-7452.yml) | 32 cores/socket AMD EPYC 7452 @ 2.35 GHz |
| [[Zen_EPYC-7451](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen_EPYC-7451.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen_EPYC-7451.yml) | 24 cores/socket AMD EPYC 7451 @ 2.3 GHz |
| [[Zen_Ryzen7-1700X](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen_Ryzen7-1700X.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/Zen_Ryzen7-1700X.yml) | 8 cores/socket AMD Ryzen 7 1700X @ 2.90 GHz |
| [[BroadwellEP_E5-2697v4_CoD](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/BroadwellEP_E5-2697v4_CoD.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/BroadwellEP_E5-2697v4_CoD.yml)           |       18 core Intel(R) Xeon(R) Broadwell EN/EP/EX E5-2697 v4 CPU with CoD enabled @ 2.3 GHz | 
| [[HaswellEP_E5-2695v3](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/HaswellEP_E5-2695v3.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/HaswellEP_E5-2695v3.yml)           |       14 core Intel(R) Xeon(R) Haswell EN/EP/EX E5-2695 v3 CPU @ 2.3 GHz | 
| [[HaswellEP_E5-2695v3_CoD](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/HaswellEP_E5-2695v3_CoD.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/HaswellEP_E5-2695v3_CoD.yml)           |       14 core Intel(R) Xeon(R) Haswell EN/EP/EX E5-2695 v3 CPU with CoD enabled @ 2.3 GHz  | 
| [[IvyBridgeEP_E5-2660v2](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/IvyBridgeEP_E5-2660v2.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/IvyBridgeEP_E5-2660v2.yml)           |       10 core Intel(R) Xeon(R) IvyBridge EN/EP/EX E5-2660 v2 CPU @ 2.2 GHz | 
| [[IvyBridgeEP_E5-2690v2](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/IvyBridgeEP_E5-2690v2.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/IvyBridgeEP_E5-2690v2.yml)           |       10 core Intel(R) Xeon(R) IvyBridge EN/EP/EX E5-2690 v2 CPU @ 3.0 GHz | 
| [[SandyBridgeEP_E5-2680](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SandyBridgeEP_E5-2680.yml)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/nodelevel/machine-files/SandyBridgeEP_E5-2680.yml)           |    8 core Intel(R) Xeon(R) SandyBridge EN/EP E5-2680 CPU @ 2.7 GHz   | 

<a name="help"></a>
**DisCostiC help**:thought_balloon:

`./discostic --help` and `./discostic --version` print the text from `help()` and `version()` in [[include/macro.hpp](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/include/macro.hpp)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/include/macro.hpp). The version line is `v1.0 (initial release)`. The parameter list is:

```
task_per_node              number of runing processes on one node
number_of_processes        number of runing processes on all nodes
idlewave                   1 to insert delay and create idlewave.
which_rank                 which rank should introduce the disturbance
at_timestep                at which timestep the given rank should introduce the disturbance
desync                     0 to turn off the desynchronization feature and 1 to turn on.
comm_model                 0 for LogGP model and 1 for HOCKNEY model
filename                   [optional: for debug puspose] output file name that contain details of the generated graph
timeunit_conv              time multiplier for conversation from baseline unit of nanoseconds to some other unit
chromevizfilename          the name of the output file contains all time rank tracing data for visulization with Chrome tracing browser
Verbose                    enable/disable more verbose output (0=disable, 1=enable)
batchmode                  enable/disable batchmode (0=disable i.e., printing performance for each rank, 1=enable i.e., never print detailed all rank info)
micro_architecture
FP_instructions_per_cycle
benchmark_kernel
P2P_mode                   choose either of FILE, SRC, LBL, SRC modes. Concatenated with benchmark kernel during runtime to determine which P2P file to use.
FLOPs_per_iteration        number of flops in one iteration
R_streams                  number of read streams
W_streams                  number of write streams
datasize_in_GB             number of array elements * (R_streams + W_streams) * size of datatype
penalty                    penalty in nanoseconds. Used only in LBL and COMP mode.
compiler-flags
pmodel
vvv
cache-predictor
```

`P2P_mode` is what `--help` prints. The shipped [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) leaves `P2P_mode` commented out and sets `benchmark_kernel` to the full header name. `heteregeneous`, `collective_mode`, and `number_of_timesteps` are read by the simulator and are not listed by `--help`. The spelling `compiler-flags` in the help text does not match `compiler_flags` in `config.cfg`.

<a name="automating-dsel-generation-through-static-analysis"></a>
## 👩‍💻 Automating DSEL generation through static analysis

Static analysis is the most reliable for regular communication and known problem sizes. Unstructured or rank-unique patterns need a hand-written DSEL, and some kernels (for example HPCG SpMV) need manual extensions.

To perform the static analysis, the following procedure must be followed before running the DisCostiC batch script:
```
pip install -r staticanalysis/requirements.txt
cd staticanalysis
python Convert-<benchmark_kernel>.py
```
Converters in this tree include `Convert-HEAT.py`, `Convert-HPCG.py`, `Convert-STREAM.py`, and `Convert-POISSONNS.py`.

| Files                  | Description | 
| --------------------- | ------------- | 
| `Convert-<benchmark_kernel>.py`          | A helper script that takes the original code and, through annotation, locates code loops and communication and identifies user-defined variables, such as dim_x and dim_y in the Cartesian stencil heat.c code, and ultimately generates DSEL code. | 
| `[requirements.txt](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/staticanalysis/requirements.txt)`               | Each (sub)dependency is listed and pinned using "==" to specify a particular package version; see [requirements.txt](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/staticanalysis/requirements.txt). This project makes use of the lightweight `Python tree data structure` [[anytree==2.8.0](https://pypi.org/project/anytree)](https://pypi.org/project/anytree) and `type hints for Python 3.7+` [[typing_extensions==4.4.0](https://pypi.org/project/typing-extensions)](https://pypi.org/project/typing-extensions). These dependencies are later installed (normally in a virtual environment) through pip using the `pip install -r staticanalysis/requirements.txt` command. The generated tree's syntax is the same as the original C/C++ code. | 

For the specified program, this will produce the following files:

| Files                  | Location       |Description | 
| --------------------- | ------------- | ------------- | 
| `<benchmark_kernel>.c`          |  [[nodelevel/kernels](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/kernels)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/nodelevel/kernels)  | It comprises only the generated computational loop kernel of the MPI parallel program. | 
| `<benchmark_kernel>_<kernel_mode>.hpp`   |  [[test](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/test)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/test)               | It includes the entire generated code expressed in DisCostiC DSEL language. | 

<a name="essential-routines"></a>
📝 **Essential DisCostiC routines**:thought_balloon:

The goal is to offer convenient, compact and practically usable application programming interfaces (APIs) with appropriate abstractions. It provides information about the call tree and attributes for communication (volume, mode, and protocol) and computation (data access pattern, flop count).
 

```cpp
1. DisCostiC->Rank_Init(DisCostiC::Indextype rank);

2. DisCostiC->SetNumRanks(DisCosTiC::Datatype numrank);

3. DisCostiC->Exec("LBL:STREAM_TRIAD", 
					DisCostiC::Event depending_operations);
   DisCostiC->Exec("COMP:TOL=2.0||TnOL=1.0|TL1L2=3.0|TL2L3=6.0|TL3Mem=14.2", 
   					DisCostiC::Event depending_operations);
   DisCostiC->Exec("FILE:stream-triad.c//BREAK:STREAM//./nodelevel/machine-files/IcelakeSP_Platinum-8360Y.yml//18//-D N 1000000", 
   					DisCostiC::Event depending_operations);
   DisCostiC->Exec("SRC:double s, a[N],b[N],c[N];\n\nfor(int i=0; i<N; i++)\n\ta[i]=b[i]+s*c[i];\n//BREAK:STREAM//./nodelevel/machine-files/IcelakeSP_Platinum-8360Y.yml//18//-D N 1000000",
   					DisCostiC::Event depending_operations);

4. DisCostiC->Send(const void *message, 
                    DisCosTiC::Datatype sending_message_size_in_bytes, 
                    DisCostiC::Datatype sending_message_datatype, 
                    DisCostiC::Indextype destination_rank,
                    DisCostiC::Commtype communicator, 
                    DisCosTiC::Event depending_operations);

5. DisCostiC->Isend(const void *message, 
                    DisCosTiC::Datatype sending_message_size_in_bytes, 
                    DisCostiC::Datatype sending_message_datatype, 
                    DisCostiC::Indextype destination_rank,
                    DisCostiC::Commtype communicator,
                    DisCostiC::Request *request,
                    DisCosTiC::Event depending_operations);

6. DisCostiC->Recv(const void *message, 
                    DisCosTiC::Datatype receiving_message_size_in_bytes, 
                    DisCostiC::Datatype receiving_message_datatype, 
                    DisCostiC::Indextype source_rank,
                    DisCostiC::Commtype communicator, 
                    DisCosTiC::Event depending_operations);

7. DisCostiC->Irecv(const void *message,
                    DisCosTiC::Datatype receiving_message_size_in_bytes, 
                    DisCostiC::Datatype receiving_message_datatype, 
                    DisCostiC::Indextype source_rank,
                    DisCostiC::Commtype communicator,
                    DisCostiC::Request *request,
                    DisCosTiC::Event depending_operations);
					
8. DisCostiC->Collective(collectiveType,
                    root,
                    size_bytes,
                    rank,
                    numRanks,
                    depending_operations,
                    algorithm);

9. DisCostiC->Rank_Finalize(); 

```

<a name="DSEL"></a>
📝 **Code blueprint as DisCostiC input**:thought_balloon:

The following DSEL code example shows the simplest illustration of how the domain knowledge of the applications is expressed in the DisCostiC language:

```cpp
DisCostiC::Event recv, send, comp;  
for (auto rank : DisCostiC::getRange(systemsize))
{
   DisCostiC->Rank_Init(rank);
   DisCosTiC->SetNumRanks(systemsize);
   /* initialization */
   comp = DisCostiC->Exec("LBL:STREAM_TRIAD", recv);
   send = DisCostiC->Send(res, 8, MPI_DOUBLE, (rank + 1) % systemsize, MPI_COMM_WORLD, comp);
      if(rank != 0)
      {
         recv = DisCostiC->Recv(res, 8, MPI_DOUBLE, rank - 1, MPI_COMM_WORLD, comp);
      }
      else
      {
         recv = DisCostiC->Recv(res, 8, MPI_DOUBLE, systemsize - 1, MPI_COMM_WORLD, comp);
      }
   DisCostiC->Rank_Finalize(); 
} 
```

Collective calls use the signature in routine 8 above. Mode flags, algorithms, and the multi-kernel and heterogeneous placements are in [[README_COLLECTIVE.md](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#modes)](#modes).

<a name="documentation"></a>
📝 **Code documentation: suite of C++ data structures and enumerated types**:thought_balloon:

The HTML and LaTeX documentation can be generated by [[doxygen](http://www.doxygen.nl/)](http://www.doxygen.nl). To build the documentation, navigate to the [[Doxyfile](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/Doxyfile)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/Doxyfile) file available in the current directory and run the command:

```
doxygen Doxyfile
```
After `doxygen Doxyfile`, the HTML tree is `doc/html/index.html`. The generated HTML is committed under `doc/html/` and published at <https://rrze-hpc.github.io/DisCostiC-Sim/doc/html/index.html>. The documentation shipped with this tree is the Markdown guides in `doc/`.

* **Single Operation**: accessors for local operations and their individual information at a certain grid point

| Metadata information                  | Description   | 
| ------------------------------------- | ------------- | 
| `bufSize`						| Number of bytes (data size) transmitted in the communication operation (no real buffer size for comp, just added for completeness)        | 
| `DepOperations`				| Dependencies for blocking routines, i.e., other operations that depend on this current operation      | 
| `IdepOperations`				| Dependencies for non-blocking routines, i.e., other operations that depend on the current operation   | 
| `depCount`					| Number of dependencies for this current operation             | 
| `label`						| Index/identifier of this current operation for each rack      | 
| `target` 						| Rank of target/partner (source for recv or destination for send or no real target for comp but added for completeness)    | 
| `rank`      					| Owning rank of this current operation     | 
| `tag`							| Tag of this current operation	(no real tag for comp, just added for completeness) | 
| `node`						| Node or processing element for this current operation		    | 				
| `network`						| Type of network for this current operation    | 
| `time`						|	Ending time of this current operation   | 
| `starttime`					|	Starting time of this current operation | 
| `type`								| Type of this current operation    | 

```cpp
enum Operation_t { // operation types
    SEND = 1,      // send
    RECV = 2,      // receive
    COMP = 3,      // computation
    MSG = 4        // message
};
```

  				
| Metadata information | Description | 
| --------------------- | -------------  |  
| `mode`	|  mode of this current calling operation |  

```cpp
enum Mode_t {  // blocking versus non-blocking communication
    NONBLOCKING, // Isend, Irecv: return when the operation starts
    BLOCKING     // Send, Recv: return when the operation finishes
};
```

* **Performance model**

| Metadata information     | Description | 
| --------------------- | ------------- | 
| `model`				| Analytic first-principle performance model for computation and communication | 

```cpp
enum Model_t { // performance model in use
    Roofline, // computation
    ECM,      // computation, with cache and memory layers
    LOGGP,    // communication
    HOCKNEY   // communication, latency and bandwidth
};
```

* **Custom data types, keywords and high-level classes functionality**:thought_balloon:

    * **accessors** for local vectors and matrices and their individual components without the need for index accesses
    * **abstract base classes** for the AST-generated grid to access the operations and their associated features
    * **solver-specific data types**, e.g., time steps, operations, identifiers, etc., are declared globally (or part of a special global declaration block)
```cpp
    * DisCostiC::Timetype
    * DisCostiC::Datatype
    * DisCostiC::Indextype
    * DisCostiC::Networktype
```


<a name="modes"></a>
## 🧭 Modes

DisCostiC selects behavior with several independent modes. Collective mode is one of them. Kernel modes choose how a compute kernel is timed. Multi-kernel mode chains two compute phases. Heterogeneous mode places ranks on two system descriptions. `exchange_mode` (message size, step, direction, periodicity) stays in the [[configuration tables](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#configuration)](#configuration) of the main README.

<a name="kernel-modes"></a>
📝 **Kernel modes**💬

`kernel_mode` is `COMP`, `LBL`, `FILE`, or `SRC`. The summary table is in the [[main README](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#configuration)](#configuration). `FILE` and `SRC` call [[Kerncraft](https://github.com/RRZE-HPC/kerncraft)](https://github.com/RRZE-HPC/kerncraft). `COMP` and `LBL` do not. The `Exec` string carries the mode:

```cpp
// LBL — pre-recorded ECM from nodelevel/configs
DisCosTiC->Exec("LBL:STREAM_TRIAD", deps);

// COMP — ECM layer times in nanoseconds
DisCosTiC->Exec("COMP:TOL=2.0||TnOL=1.0|TL1L2=3.0|TL2L3=6.0|TL3Mem=14.2", deps);

// FILE — kernel source from nodelevel/kernels
DisCosTiC->Exec("FILE:stream-triad.c//BREAK:STREAM//./nodelevel/machine-files/IcelakeSP_Platinum-8360Y.yml//18//-D N 1000000", deps);

// SRC — C source inline, then //BREAK:
DisCosTiC->Exec("SRC:...source...//BREAK:STREAM//./nodelevel/machine-files/IcelakeSP_Platinum-8360Y.yml//18//-D N 1000000", deps);
```

Headers follow `<BENCHMARK>_<MODE>.hpp` under [[test](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/test)](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/test), for example `STREAM_FILE`, `STREAM_SRC`, `STREAM_LBL`, and `STREAM_COMP`. Set `benchmark_kernel` in [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) to that header name without `.hpp`.

<a name="collective-mode"></a>
📡 **Collective mode**💬

Set `collective_mode = 1` in [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg). The simulator then runs **one timestep**. `heteregeneous` must be `0`. Combining `collective_mode = 1` with `heteregeneous = 1` is rejected at startup.

[[test/STREAM_COLLECTIVE.hpp](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/test/STREAM_COLLECTIVE.hpp)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/test/STREAM_COLLECTIVE.hpp) runs a STREAM `Exec` and then `DisCosTiC->Collective(...)`. The header reads three keys from `[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)`. The shipped [config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) does not define them, so a `STREAM_COLLECTIVE` run needs these lines added:

| Key | Role |
| --------------------- | ------------- |
| `collective_type` | `DisCosTiC::CollectiveType`: `COLL_BCAST` = 0, `COLL_REDUCE` = 1, `COLL_ALLREDUCE` = 2 |
| `collective_algorithm` | Algorithm id for that type |
| `collective_bytes` | Collective payload in bytes |

| Type | Algorithm enum | Value |
| --------------------- | ------------- | ------------- |
| `COLL_BCAST` | `BCAST_BINOMIAL` | 0 |
| `COLL_BCAST` | `BCAST_RING` | 1 |
| `COLL_REDUCE` | `REDUCE_BINOMIAL` | 0 |
| `COLL_ALLREDUCE` | `ALLREDUCE_RECURSIVE_DOUBLING` | 0 |

[[include/CollectiveModel.hpp](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/include/CollectiveModel.hpp)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/include/CollectiveModel.hpp) builds the broadcast, reduce, and allreduce schedules from LogGP or Hockney parameters for intra-chip, inter-chip, and inter-node scopes. The call shape used by `STREAM_COLLECTIVE` is:

```cpp
collective = DisCosTiC->Collective(
    coll_type,
    root, coll_bytes,
    rank, systemsize, comp,
    static_cast<uint8_t>(coll_algo));
```

<a name="multi-kernel-mode"></a>
🧩 **Multi-kernel mode**💬

Two compute phases in one timestep use `part1` and `part2` in [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg). Each phase has its own `Exec` mode (`FILE`, `LBL`, `SRC`, or `COMP`). The shipped config sets `part1 = STREAM` and `part2 = TRIAD`.

| Header | What it chains |
| --------------------- | ------------- |
| `TWOKERNEL` | Two compute kernels selected by `part1` / `part2` |
| `PITRIADFILE` | Pi and STREAM/TRIAD in `FILE` mode |
| `PITRIADLBL` | Pi and STREAM/TRIAD in `LBL` mode |
| `RTOF4` | Ray tracing and optical flow in `LBL` mode |

Kerncraft and the per-rank ECM config copy run once per kernel, not once per modeled rank. See [[include/AST.hpp](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/include/AST.hpp)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/include/AST.hpp).

<a name="heterogeneous-mode"></a>
🖥️ **Heterogeneous mode**💬

`heteregeneous` is spelled that way in [[config.cfg](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/config.cfg) and in [[src/DisCosTiC.cpp](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/src/DisCosTiC.cpp)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/src/DisCosTiC.cpp).

| `heteregeneous` | System |
| --------------------- | ------------- |
| `0` | One system: `number_of_processes` ranks on `micro_architecture` |
| `1` | Two systems: primary ranks plus `secondary_number_of_processes` ranks on `secondary_micro_architecture` |

Secondary keys in `config.cfg` include `secondary_task_per_node`, `secondary_compiler_flags`, `secondary_pmodel`, `secondary_N`, `secondary_dim_x`, `secondary_dim_y`, and `secondary_penalty`. This mode is independent of collective mode and cannot be combined with `collective_mode = 1`.


<a name="mpi-parallelized-implementation"></a>
## 🧐 MPI-parallelized DisCostiC implementation

DisCostiC is itself an MPI program. Launch it with `number_of_processes + 1` ranks: one controller rank (`Q_0`) and one simulator rank (`Q_i`) for each simulated application rank (`P_i`). `MPI_Comm_split` puts the controller on its own side of the communicator. The remaining ranks advance the discrete-event schedule and exchange serialized operation metadata with blocking or non-blocking MPI. The controller merges trace output and prints verbose logs.

Simulator process count follows the simulated rank count. Very large runs may need distributed event scheduling; that limit is listed under [[Planned features](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#library-limitations)](#library-limitations).

The underlying principle of parallel simulation is that each operation's entire data is transmitted via blocking or non-blocking MPI routines to the processes it communicates with.

| Terms                  | Description | 
| --------------------- | ------------- | 
| `simulated processes P_i`    | processes from the application point of view | 
| `simulator processes Q_i`    | processes from the parallel simulation framework point of view | 
| `master simulator process Q_0`  | master process from the parallel simulation framework point of view | 


**Initialization**:thought_balloon:
In the MPI implementation, only the master process of the default communicator makes any print calls for debug and verbose output reporting, and all other processes of the new communicator initialize root operations only once in each run. 

**MPI-parallelized**

```cpp
int ierr, process_Rank, size_Of_Cluster, sucesss, N_process_Rank, N_size_Of_Cluster;
MPI_Comm newcomm;
ierr = MPI_Init(NULL, NULL);
ierr = MPI_Comm_rank(MPI_COMM_WORLD, &process_Rank);

MPI_Comm_split(MPI_COMM_WORLD, (process_Rank) < 1 ? 1 : 2, 1, &newcomm);
ierr = MPI_Comm_rank(newcomm, &N_process_Rank);
ierr = MPI_Comm_size(newcomm, &N_size_Of_Cluster);
ierr = MPI_Comm_rank(MPI_COMM_WORLD, &process_Rank);
ierr = MPI_Comm_size(MPI_COMM_WORLD, &size_Of_Cluster);
std::queue<int> test;
MPI_Status status;
MPI_Request request;
    
DisCostiC_Timetype starttimeProcess;
DisCostiC::DisCostiC_OP operation, operation_og;		
int iter = 0;

iter = ((rankLocalIt->getNumOps()) / 3);

if (rank == N_process_Rank)
{
 operation_og = copy(op, operation_og);
 operation = op;
 starttimeProcess = operation.starttime;
}
```

**Serialized**

```cpp
op.numOpsInQueue = numOpsInQueue++;
queue.emplace(op);
```


**Start of simulation**:thought_balloon:
Do loop over the number of iterations and the number of steps per iteration. Processes connected to the new communicator, or "newcomm," are only used in the main simulation.

**MPI-parallelized**

```cpp
rank = N_process_Rank;
bool cycle = true;
int iter_num = 1;
do{ //!< over the number of iterations
  do{ //!< over the number of steps per iteration
```

**Serialized**

```cpp
do{
  queue.pop();
```

Within each ccNUMA domain, runtime corrections are made by monitoring the number of processes that are concurrently engaged in each computation and communication step. 

**SEND operation**:thought_balloon:
The currently active process sends the operation object or array to the process listed as "operation.target," which is specific to the communication pattern simulation program.
 
**MPI-parallelized**

```cpp
operation.type = DisCostiC::Operation_t::RECV;
operation.starttime = operation.time;

int temp = oSuccessor[operation.rank][operation.node];
                        
double arr[13];                   
*serialize(operation, temp, arr);
if (operation.mode == DisCostiC::Mode_t::NONBLOCKING){
  MPI_Isend(&arr, 13, MPI_DOUBLE, operation.target, operation.tag, newcomm, &request);
}else{
  MPI_Send(&arr, 13, MPI_DOUBLE, operation.target, operation.tag, newcomm);
}

finishedRankList.push_back(operation.rank);
operation.type = DisCostiC::Operation_t::RECV;
cycle = true;
```

**Serialized**

```cpp
std::swap(operation.rank,operation.target);
queue.emplace(operation);
```


**RECV operation**:thought_balloon:
The currently running process receives the operation object or array from the process listed as "operation.target".
 
**MPI-parallelized**

```cpp
double brr[13];
if (operation.mode == DisCostiC::Mode_t::NONBLOCKING){
  MPI_Irecv(&brr, 13, MPI_DOUBLE, MPI_ANY_SOURCE, operation.tag, newcomm, &request);
}else{
  MPI_Irecv(&brr, 13, MPI_DOUBLE, MPI_ANY_SOURCE, operation.tag, newcomm, &request);
}
*deserialize(operation, temp, brr);                   
oSuccessor[operation.rank][operation.node] = brr[12];
cycle=true;
operation.numOpsInQueue = numOpsInQueue++;
finishedRankList.push_back(operation.rank);

operation.type = DisCostiC::Operation_t::MSG;
```

**Serialized**

```cpp
finishedRankList.push_back(operation.rank);
DisCostiC::DisCostiC_queueOP matchedOP;
if(M.listmatch(operation, &UMQ[operation.rank], &matchedOP))

else { 
 DisCostiC::DisCostiC_queueOP nOp;
 nOp.bufSize = operation.bufSize;
 nOp.src = operation.target;
 nOp.tag = operation.tag;
 nOp.label = operation.label;
 recvQueue[operation.rank].push_back(nOp);
}
```


**MSG operation**:thought_balloon:
If MSG is not found, the cycle will continue (cycle = true) until it is found.
 
**MPI-parallelized**

```cpp
if ((earliestFinish = operation.time) <= ...){
 ...
 operation.numOpsInQueue = numOpsInQueue++;
 ...
 iter_num++;		
 cycle = false;		        		
}else{
 ...
 cycle = true;
}
```

**Serialized**

```cpp
if ((earliestFinish = operation.time) <= ...){
 ...
 DisCostiC::DisCostiC_queueOP matchedOP;
 if(M.listmatch(operation, &recvQueue[operation.rank], &matchedOP)) { 
 ...
 }else { 
 #ifdef USE_VERBOSE 
 std::cout << "[MSG ==> NOT FOUND] in receive queue - add to unexpected queue"<< std::endl;
 #endif
 DisCostiC::DisCostiC_queueOP nOp;
 nOp.bufSize = operation.bufSize;
 nOp.src = operation.target;
 nOp.tag = operation.tag;
 nOp.label = operation.label;
 nOp.starttime = operation.time; // when it was started
 UMQ[operation.rank].push_back(nOp);
 }
}else{
 ...
 queue.emplace(operation);
}
```


**Adding new sorted operations in queue in order**:thought_balloon:

The parallel path does not add a separate snippet in this step.

**Serialized**

```cpp
newOps=false;

newOps = true;
op.numOpsInQueue=numOpsInQueue++;

queue.emplace(op);
```


**End of while statement**:thought_balloon:
The end of the do loops over the number of iterations and the number of steps per iteration.
The necessary information gathered from all processes of the new communicator is communicated to the default communicator's master process.
 
**MPI-parallelized**

```cpp
while (cycle);
 cycle = true;
 operation_og.time = oSuccessor[operation.rank][operation.node];
 operation = copy(operation_og, operation);
 } while (iter_num <= iter);
 double arr[13];
 double brr[13];
 *serialize(operation, oSuccessor[rank][operation.node], arr);
 *finalize(oSuccessor[rank][operation.node], numRanks, numOpsInQueue, rank, operation.node, brr);
 MPI_Send(&brr, 13, MPI_DOUBLE, 0, 1, MPI_COMM_WORLD);
 }
 else if (process_Rank == 0)
 {
 bool cycle = true;
 double brr[13];
 while (test.size() < numRanks)
 {
   MPI_Recv(&brr, 13, MPI_DOUBLE, MPI_ANY_SOURCE, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
   if (status.MPI_TAG == 1)
   {
     test.emplace(status.MPI_SOURCE);
     oSuccessor[brr[3]][brr[4]] = brr[0];
     numOpsInQueue = brr[2];
   }
 }
}
ierr = MPI_Comm_rank(MPI_COMM_WORLD, &process_Rank);
MPI_Barrier(MPI_COMM_WORLD);
```

**Serialized**

```cpp
while(!queue.empty() || newOps)
```


<a name="machine-files"></a>
## 🛠️ Machine files: Running `likwid_bench_auto` via SLURM on Helma

### Purpose

`likwid_bench_auto.sh` submits a SLURM job that runs kerncraft's
`likwid_bench_auto` benchmark suite on a compute node, then automatically
reformats the raw output into the kerncraft node-level machine-file layout.
Two YAML files are produced per run: the raw benchmark output and a formatted
version ready for use with kerncraft performance models.

The job must run on a real compute node (not a login node) so that:
- all physical CPU cores and cache topology are accessible,
- the CPU frequency can be pinned to a stable value for reproducible measurements.

> **Wall-time note:** Full benchmarking across all cache levels and core counts
> can exceed 24 hours.  The default `--time` in the script is a short placeholder
> (`00:05:00`) — always override it with `--time` on the `sbatch` command.
> For runs expected to exceed the standard wall-time limit, request a dedicated
> or reserved node through **NHR FAU support** before submitting.

### Environment note

The module names, versions, and load order in this script are specific to the
**NHR Helma** cluster.  Each Helma node contains two AMD EPYC 9965 processors,
each with 192 cores.  The benchmark targets a **single processor (192 cores)**,
not the full node (384 cores).  On any other HPC system the module stack will
differ — software names, version numbers, and dependency constraints vary between
clusters and change over time as the system software is updated.  Before running
on a different system:

1. Check available modules: `module avail python`, `module avail likwid`
2. Confirm the loaded environment: `module list`
3. Verify LIKWID and kerncraft versions are compatible.

### Before running — required directory setup

The script writes SLURM logs to `outputs/logs/` and `outputs/errors/`.  Create
these directories once in your project root before the first submission:

```bash
mkdir -p outputs/{logs,errors}
```

The `outputs/` directory is listed in `.gitignore` and will not appear in
`git status`.

### Submitting the job

```bash
sbatch --cpus-per-task=<N> --cpu-freq=<FREQ> --time=<HH:MM:SS> [sbatch-flags] \
  scripts/likwid_bench_auto.sh [OUT]
```

#### Required sbatch flags

Both flags must be provided on the `sbatch` command line.  The job aborts
immediately if either is missing.

| Flag | Description |
|------|-------------|
| `--cpus-per-task=N` | Number of CPUs to allocate. SLURM sets `$SLURM_CPUS_PER_TASK`; `srun` reads it automatically. |
| `--cpu-freq=FREQ` | CPU frequency spec. SLURM sets `$SLURM_CPU_FREQ`; `srun` enforces it at the task-step level. |

`FREQ` follows the format `<min_kHz>-<max_kHz>:<governor>`.  Setting min and max
to the same value pins the frequency; `performance` disables turbo scaling.
For a single Helma processor (AMD EPYC 9965, 192 cores) the nominal clock is
**2.25 GHz**: `2250000-2250000:performance`.

#### Positional script argument

| Position | Variable | Default | Description |
|----------|----------|---------|-------------|
| `$1` | `OUT` | `machine-files/<timestamp>-machine-file.yml` | Output path for the raw machine-model YAML |

The timestamp in the default filename is generated at job start in the format
`YYYYMMDD_HHMMSS`, e.g. `machine-files/20250427_143012-machine-file.yml`.

#### `#SBATCH` defaults

These apply when the corresponding flag is not passed on the `sbatch` command
line.  `--cpus-per-task` and `--cpu-freq` are intentionally absent — both are
required and must always be provided explicitly.

| Directive | Default | Note |
|-----------|---------|------|
| `--partition` | `cpu` | |
| `--time` | `00:05:00` | Placeholder — always override; full runs take up to 24 h |

#### Environment variable overrides

| Variable | Default | Description |
|----------|---------|-------------|
| `LIKWID_BENCH_AUTO_EXTRA` | _(empty)_ | Extra flags forwarded to `kerncraft.machinemodel` |

#### Examples

```bash
# Helma: benchmark one full processor (192 cores, 2.25 GHz pinned), 24 h wall time
sbatch --cpus-per-task=192 --cpu-freq=2250000-2250000:performance --time=24:00:00 \
  scripts/likwid_bench_auto.sh

# Same, with a named output file
sbatch --cpus-per-task=192 --cpu-freq=2250000-2250000:performance --time=24:00:00 \
  scripts/likwid_bench_auto.sh machine-files/helma_epyc9965.yml

# Half the cores of one processor (96 cores), 48 h wall time
sbatch --cpus-per-task=96 --cpu-freq=2250000-2250000:performance --time=48:00:00 \
  scripts/likwid_bench_auto.sh machine-files/helma_96core.yml
```

### Post-processing — automatic reformatting

After the benchmark finishes, the script runs an inline Python reformatter that
converts the raw `likwid_bench_auto` YAML output into the kerncraft node-level
machine-file layout (field ordering and structure compatible with existing
machine files such as `Zen2_EPYC-7452.yml`).

The formatted file is written next to the raw file with a `_formatted` suffix:

| Raw output | Formatted output |
|------------|-----------------|
| `machine-files/20250427_143012-machine-file.yml` | `machine-files/20250427_143012-machine-file_formatted.yml` |
| `machine-files/helma_epyc9965.yml` | `machine-files/helma_epyc9965_formatted.yml` |

The `benchmarks:` block (kernels and measurement arrays) is preserved verbatim
from the raw file — the reformatter only reorders and restructures the
surrounding metadata.

**Dependencies:** the reformatter requires PyYAML (`import yaml`).  The script
installs it automatically in user space (`pip install --user pyyaml`) if it is
not already available, in the same way kerncraft is handled.

### Output locations

| File | Path |
|------|------|
| Raw machine-model YAML | `machine-files/<timestamp>-machine-file.yml` |
| Formatted machine-model YAML | `machine-files/<timestamp>-machine-file_formatted.yml` |
| SLURM stdout log | `outputs/logs/likwid_bench_auto.o<jobid>` |
| SLURM stderr log | `outputs/errors/likwid_bench_auto.e<jobid>` |


<a name="demo"></a>
## 🧪 Validation demo
Validation suite for **DisCostiC** (Distributed Cost in Cluster).

Each folder is self-contained: benchmark, DisCostiC configs, SLURM jobs, results, and figures. Demos run on Intel Ice Lake-SP (ICX) and, where noted, Sapphire Rapids (SPR) at NHR@FAU (Fritz).

### Demos

| Demo | Kernel | Stages | README |
|------|--------|--------|--------|
| [`[1_triad/](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/1_triad)`](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/1_triad) | STREAM Triad (`STREAM_FILE`) | 1–5 · ICX + SPR · O3 + O1 (stages 2–3) | [`[1_triad/README.md](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/1_triad/README.md)`](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/1_triad/README.md) |
| [`[2_heat/](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/2_heat)`](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/2_heat) | Jacobi 2D (`HEAT_FILE`) | 1–5 · ICX · O3 + penalty | [`[2_heat/README.md](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/2_heat/README.md)`](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/2_heat/README.md) |
| [`[3_pisolver-stream/](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/3_pisolver-stream)`](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/3_pisolver-stream) | Pi + STREAM (`PITRIADLBL`) | 1–5 · ICX · O3 | [`[3_pisolver-stream/README.md](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/3_pisolver-stream/README.md)`](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/3_pisolver-stream/README.md) |
| [`[4_raytracing-opticalflow/](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/4_raytracing-opticalflow)`](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/4_raytracing-opticalflow) | Ray tracing + optical flow (`RTOF4`) | 1–5 · ICX · O3 | [`[4_raytracing-opticalflow/README.md](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/4_raytracing-opticalflow/README.md)`](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/4_raytracing-opticalflow/README.md) |
| [`[5_collectives/](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/5_collectives)`](https://github.com/RRZE-HPC/DisCostiC-Sim/tree/main/demo/5_collectives) | MPI collectives vs IMB | 1–2 · ICX | [`[5_collectives/README.md](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/5_collectives/README.md)`](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/5_collectives/README.md) |

This `demo/` folder lives inside the [[DisCostiC-Sim](https://github.com/RRZE-HPC/DisCostiC-Sim)](https://github.com/RRZE-HPC/DisCostiC-Sim) repository. Build DisCostiC from the repository root first (see the [[main README](https://github.com/RRZE-HPC/DisCostiC-Sim/wiki/DisCostiC/_edit#compilation-and-build)](#compilation-and-build)). Scripts resolve paths from their own location and treat two levels above each demo folder (the DisCostiC-Sim root) as the repository root, so no extra setup is needed in a normal checkout. If the demo tree is moved elsewhere, point the scripts at the DisCostiC-Sim checkout:

```bash
export DISCOSTIC_ROOT=/absolute/path/to/DisCostiC-Sim   # the old name DISCOSTIC_EXTENSION_ROOT still works
```

Submit `sbatch` jobs from inside the relevant demo directory so relative `--output` and `--error` paths resolve.

```text
DisCostiC-Sim/
└── demo/
    ├── README.md
    ├── metrics.py                         # shared wall, rate, and collective formulas
    ├── 1_triad/
    ├── 2_heat/
    ├── 3_pisolver-stream/
    ├── 4_raytracing-opticalflow/
    └── 5_collectives/
```

### Run

```bash
cd demo/<N_kernel>/                     # e.g. cd demo/2_heat/
bash setup_output_dirs.sh
module load intel/2023.2.1 intelmpi/2021.16.0 python git cmake likwid
# fallback: intel/2025.2.0 intelmpi/2021.16.0

python3 run_job_chain.py --dry-run --stages 1,2,3,4,5
python3 run_job_chain.py --stages 1,2,3,4,5
python3 generate_figures.py --stages 1,2,3,4,5   # 1_triad: shared/scripts/generate_figures.py
```

The chain skips steps whose artifacts already verify. Use `--force` to re-run them. `5_collectives` uses `--stages 1,2` and generates figures for stage 1 only.

Regenerate figures from existing artifacts (run from `demo/`):

```bash
python3 1_triad/shared/scripts/generate_figures.py --stages 1,2,3,4,5
python3 2_heat/generate_figures.py --stages 1,2,3,4,5
python3 3_pisolver-stream/generate_figures.py --stages 1,2,3,4,5
python3 4_raytracing-opticalflow/generate_figures.py --stages 1,2,3,4,5
python3 5_collectives/generate_figures.py --stages 1
```

### How results are scored

HEAT, STREAM, Pi, and ray tracing + optical flow score **wall time**. The simulated value is the max-rank `runtime [s]` in the pass-2 block `FULL APPLICATION PERFORMANCE (for all ranks):`. The measured value is `wall_seconds` in the stage TSV. Duplicate `config` rows: the last row wins.

```
wall_err = (sim − meas) / meas
```

The collectives demo scores **min and max collective duration** against IMB, not application wall.

Derived rates (GFlop/s, GB/s, Mpix/s, efficiency) are computed in [`[metrics.py](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/metrics.py)`](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/demo/metrics.py) from that same wall. They are not hardware-counter measurements. Because a rate is proportional to `1/wall`:

```
rate_err = −wall_err / (1 + wall_err)
```

Kernel-split timers (Pi `TriadTime` / `PiTime`, ray tracing `Timer ray-tracing` / `Timer optical-flow`) are extra measured-only CSV columns and are not scored.

| Kind | Path |
|------|------|
| Measured TSV | `stageN-*/results/measured/stageN-measured*.tsv` |
| Simulated wall | `stageN-*/results/simulated/<config>/slurm-discostic-pass2.out` |
| Figures and CSV | `stageN-*/figures/` (HEAT also `figures-penalty/`; STREAM stages 2–3 also `figures-o1/`) |
| Stage 4 trace | sim `stage4-idlewave/results/simulated/…/*.single.stf`; measured `…/measured-trace/…` |

### Adding a kernel demo

1. Create `demo/<N_kernel>/` next to the existing demos, using the next free number.
2. Keep scripts, configs, and benchmarks inside that demo.
3. Add `<N_kernel>/README.md` and link it from the table above.


<a name="library-limitations"></a>
## 🚀 Planned features for further development

* Threading model beyond message passing
* Networking-level contention model
* Energy consumption model


<a name="references"></a>
## 📚 References about the theory of potential application scenarios for DisCostiC

[1]: A. Afzal et al.: Propagation and Decay of Injected One-Off Delays on Clusters: A Case Study. [[DOI:10.1109/CLUSTER.2019.8890995](https://doi.org/10.1109/CLUSTER.2019.8890995)](https://doi.org/10.1109/CLUSTER.2019.8890995)

[2]: A. Afzal et al.: Desynchronization and Wave Pattern Formation in MPI-Parallel and Hybrid Memory-Bound Programs. [[DOI:10.1007/978-3-030-50743-5_20](https://doi.org/10.1007/978-3-030-50743-5_20)](https://doi.org/10.1007/978-3-030-50743-5_20)

[3]: A. Afzal et al.: Analytic Modeling of Idle Waves in Parallel Programs: Communication, Cluster Topology, and Noise Impact. [[DOI:10.1007/978-3-030-78713-4_19](https://doi.org/10.1007/978-3-030-78713-4_19)](https://doi.org/10.1007/978-3-030-78713-4_19)

[4]: A. Afzal et al.: The Role of Idle Waves, Desynchronization, and Bottleneck Evasion in the Performance of Parallel Programs. [[DOI:10.1109/TPDS.2022.3221085](https://doi.org/10.1109/TPDS.2022.3221085)](https://doi.org/10.1109/TPDS.2022.3221085)

[5]: A. Afzal et al.: Analytic performance model for parallel overlapping memory-bound kernels. [[DOI:10.1002/cpe.6816](https://doi.org/10.1002/cpe.6816)](https://doi.org/10.1002/cpe.6816)

[6]: A. Afzal et al.: Exploring Techniques for the Analysis of Spontaneous Asynchronicity in MPI-Parallel Applications. [[DOI:10.1007/978-3-031-30442-2_12](https://doi.org/10.1007/978-3-031-30442-2_12)](https://doi.org/10.1007/978-3-031-30442-2_12)

[7]: A. Afzal et al.: Making applications faster by asynchronous execution: Slowing down processes or relaxing MPI collectives. [[DOI:10.1016/j.future.2023.06.017](https://10.0.3.248/j.future.2023.06.017)](https://10.1016/j.future.2023.06.017)


<a name="license"></a>
## 🔒 License
 
[[AGPL-3.0](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/LICENSE)](https://github.com/RRZE-HPC/DisCostiC-Sim/blob/main/LICENSE)
 
<a name="disclaimer"></a>
## :warning: Disclaimer

> [!NOTE]
> A note to the reader: Please report any bugs to the issue tracker or contact [[ayesha.afzal@fau.de](mailto:ayesha.afzal@fau.de)](mailto:ayesha.afzal@fau.de).

<a name="acknowledgement"></a>
## 🔗 Acknowledgement

This work is funded by the **[[DFG MOD4COMP RESEARCH UNIT](https://www.mod4comp.de/)](https://www.mod4comp.de)** "Holistic Energy and Performance Modeling for Sustainable Computing".

<a name="contact"></a>
## 📱Contact

[[<img src="https://github.com/AyeshaAfzal91.png?size=115" width=115><br><sub>@AyeshaAfzal91</sub>](https://github.com/AyeshaAfzal91)](https://github.com/AyeshaAfzal91) <br><br> 
[[Ayesha Afzal](https://hpc.fau.de/faudir/ayesha-afzal)](https://hpc.fau.de/faudir/ayesha-afzal), Erlangen National High Performance Computing Center (NHR@FAU)

mailto: [[ayesha.afzal@fau.de](mailto:ayesha.afzal@fau.de)](mailto:ayesha.afzal@fau.de)