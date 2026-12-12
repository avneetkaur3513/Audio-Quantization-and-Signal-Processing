AudioLab — Digital Signal Processing
A Python-based experimental framework for audio signal processing, time-frequency analysis, quantization, and speech processing. AudioLab automates signal transformations and comparative experiments, producing audio files, visualizations, and structured numerical results for reproducible analysis.
Core capabilities
Experiment	Analysis and metrics
Sampling rate	SNR and Nyquist frequency
Audio quantization	SNR and dynamic range
Time and phase shift	Phase angle and time-domain delay
Short-Time Fourier Transform (STFT)	Time and frequency resolution
Hard and soft clipping	Distortion and clipped fraction
Aliasing and downsampling	Nyquist violations and SNR
DFT vs. FFT	Execution time and computational speedup
Speech-to-text (STT)	Audio preprocessing and parameter comparisons
Text-to-speech (TTS)	Speech synthesis and parameter sweeps


Technology stack
Python · NumPy · SciPy · librosa · Matplotlib · SoundFile · pandas

Optional speech integrations: SpeechRecognition (Google API) and pyttsx3.
Getting started
Clone the repository after renaming it:
git clone https://github.com/avneetkaur3513/AudioLab-Digital-Signal-Processing.git
cd AudioLab-Digital-Signal-Processing
pip install -r requirements.txt
Place an audio recording named speech.wav in the project root. If no readable recording is supplied, the runner uses a synthetic speech-like signal and prints a warning.
Run signal-processing experiments
python experimental_runner.py
To specify an input file and output directory:
python experimental_runner.py my_audio.wav --output-dir results
Run speech-processing experiments
Place the speech recording at Audio files/Speaking_Female.wav and run:
python run_stt_experiments.py "Audio files/Speaking_Female.wav"
python run_multi_param_experiment.py "Audio files/Speaking_Female.wav"
python run_tts_experiments.py
python generate_assignment2_report.py
For optional speech recognition and synthesis dependencies:
pip install SpeechRecognition pyttsx3
On Linux, the TTS engine may also require sudo apt-get install espeak-ng. The Google speech recognition integration requires network access. The project includes synthetic fallback signals for experiment generation; these are not equivalent to real speech recognition or synthesis results.
Project architecture
Module	Responsibility
experimental_runner.py	Orchestrates the seven DSP experiments
audio_io.py	Audio loading, resampling, quantization and SNR
fourier_analysis.py	DFT, FFT, time and phase transformations
stft_analysis.py	STFT and resolution metrics
effects.py	Clipping, downsampling and aliasing
main.py	CLI, plotting and directory utilities
stt_template.py	Speech-to-text processing
tts_template.py	Text-to-speech synthesis
run_stt_experiments.py	Comparative STT parameter experiments
run_multi_param_experiment.py	Multi-parameter STT comparisons
run_tts_experiments.py	TTS parameter sweeps
generate_assignment2_report.py	Automated Markdown report generation


Generated outputs
outputs/
├── plots/          # DSP experiment visualizations
├── audio/          # Processed WAV files
├── report_data/    # CSV metrics and consolidated JSON results
├── stt/            # STT plots, transcriptions and comparisons
├── tts/            # TTS visualizations and synthesized audio
└── assignment2/    # Generated Markdown report
The DSP experiments generate seven plots covering sampling, quantization, phase shifts, STFT, clipping, aliasing and DFT/FFT performance. Speech experiments generate additional visualizations for preprocessing comparisons and synthesis parameter sweeps.

The report_template.md file provides structured tables and figure references for recording experimental observations. The generated speech-processing report is available at outputs/assignment2/CS425_Assignment2_Report.md.
Engineering focus
- Reproducible, automated audio experiments through a command-line workflow.
- Modular separation of signal-processing, Fourier analysis and audio effects.
- Quantitative comparison of signal quality and computational performance.
- Exportable visualizations, audio artifacts and structured experimental data.
Author
Avneet Kaur · GitHub

Developed as part of CS425 Audio Processing coursework at Maynooth University.
