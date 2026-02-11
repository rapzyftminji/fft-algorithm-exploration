# FFT Algorithm Exploration

A Delphi/Pascal application focused on exploring Fast Fourier Transform (FFT) algorithms with practical applications in signal processing and ECG analysis.

## Overview

This project demonstrates various aspects of FFT implementation and analysis, including:

- **FFT vs DFT Comparison**: Side-by-side comparison of Fast Fourier Transform and Discrete Fourier Transform algorithms
- **Signal Generation**: Generate test signals with configurable sampling rates and sizes (512, 1024, 2048 samples)
- **ECG Signal Analysis**: Load and analyze real ECG data with automatic cycle segmentation
- **Windowing Functions**: Apply Rectangular and Hanning windows for spectral analysis
- **Spectral Metrics**: Calculate Mean Power Frequency (MPF) and Center Frequency (CF)
- **Waveform Segmentation**: Automatic detection and analysis of P-wave, QRS complex, and T-wave components

## Features

### Assignment 1
- Signal generation with configurable parameters
- DFT and FFT computation comparison
- Real-time visualization of frequency domain representation

### Assignment 2
- ECG data file loading and processing
- Windowing function applications (Rectangular and Hanning)
- Full signal windowing visualization

### Final Project
- Complete ECG cycle segmentation
- P-wave, QRS complex, and T-wave extraction
- Individual component FFT analysis
- Spectral metrics calculation for each segment
- Comparative analysis with different windowing techniques

## Running the Program

### Pre-compiled Executable

The easiest way to run the program is to use the pre-compiled executable:

1. Navigate to the `Win32/Debug` folder in any of the assignment directories:
   - `Assignment 1/Win32/Debug/`
   - `Assignment 2/Number 2/Win32/Debug/`
   - `Final Project/Rev. Prob. 1/Win32/Debug/`

2. Run the `.exe` file (typically `Project3.exe`)

### Building from Source

**Requirements:**
- Embarcadero Delphi RAD Studio (or compatible Pascal compiler)
- TeeChart components for visualization

**Steps:**
1. Open `Project3.dproj` in Delphi IDE
2. Build the project (Project → Build)
3. Run or compile to generate the executable in the Win32 folder

## Usage

### Tab 1: Signal Analysis
1. Select sample size (512, 1024, or 2048)
2. Click "Generate Signal" to create a test sinusoidal signal
3. Choose transform method (DFT or FFT)
4. Click "Analyze" to view frequency spectrum

### Tab 2: ECG Analysis
1. Click "Load ECG Data" to import ECG signal files
2. View the raw signal with Rectangular and Hanning windows applied
3. Click "Analyze Segments" to perform detailed FFT analysis on:
   - Complete cardiac cycle
   - P-wave segment
   - QRS complex
   - T-wave segment
4. Review spectral metrics (MPF and CF) for each segment

## Technical Details

### FFT Implementation
- Uses Cooley-Tukey radix-2 algorithm
- Supports power-of-2 transform sizes up to 16384 points
- Zero-padding for non-power-of-2 input lengths
- Bit-reversal indexing for in-place computation

### ECG Processing
- Sampling frequency: 360 Hz
- Automatic R-peak detection
- Fixed-duration windowing around R-peak (0.3s before, 0.6s after)
- Component-specific time windows based on cardiac physiology

### Spectral Metrics
- **Mean Power Frequency (MPF)**: Weighted average of frequency components
- **Center Frequency (CF)**: Frequency dividing the spectrum into two equal power regions

## File Format

The program accepts ECG data files in tab/space-separated text format:
```
time_value1    signal_value1
time_value2    signal_value2
...
```

Each assignment folder contains:
- `Project3.dpr` - Main project file
- `Unit2.pas` - Source code with FFT implementation
- `Unit2.dfm` - Form design
- `Win32/Debug/` - Compiled executable and object files

## License

Educational project for signal processing and FFT algorithm exploration.

## Author

Created as part of PSB (Pengolahan Sinyal Biomedis / Biomedical Signal Processing) coursework.
