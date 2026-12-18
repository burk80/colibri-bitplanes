# Colibri bitplanes

A software variant direction for the Colibri MoE inference engine: store each expert as its own bitplanes, Any-Precision style, so resolution becomes a runtime choice per expert instead of a fixed quantization.

Idea:
- f16 master on NVMe. The system quantizes down itself, one calibration, into a ladder: q8 working version, q4 coarse, f16 zoomed in.
- Bitplanes per expert: coarse planes of many experts resident, fine planes fetched only when an expert is zoomed in. No duplicate copies at different resolutions, no re-quantization.
- Router selects experts. Governor selects how many planes each selected expert gets, based on sensitivity, temperature, uncertainty, and free capacity.
- Coarse pass first, refine the uncertain parts. Specialize per session or agent over time.
- Parity and caching follow plane value: coarse planes protected and resident, fine planes reloadable.

Prior art: Any-Precision LLM (Park et al., ICML 2024), https://github.com/SNU-ARC/any-precision-llm
Engine: Colibri, https://github.com/JustVugg/colibri
Hardware and architecture: https://github.com/burk80/menger
Forum: https://github.com/burk80/menger/discussions

Status: design and prototype planning. First step is a pure-software experiment on CPU: convert a small MoE to bitplanes per expert, compare fixed q4 against zoom q4 to q8 on uncertain tokens, measure quality and speed. No code yet.
