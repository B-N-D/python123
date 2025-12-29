# Structural Repair Quality Analysis - User Guide

## Table of Contents
1. [Quick Start](#quick-start)
2. [Installation & Setup](#installation--setup)
3. [Running repair_analyzer.py (3-File Mode)](#running-repair_analyzerpy-3-file-mode)
4. [Running comparative_analyzer.py (2-File Mode)](#running-comparative_analyzerpy-2-file-mode)
5. [Input Data Format](#input-data-format)
6. [Understanding Error Messages](#understanding-error-messages)
7. [Parameter Guide](#parameter-guide)
8. [Output Files](#output-files)
9. [Troubleshooting](#troubleshooting)
10. [Examples](#examples)

---

## Quick Start

### For 3-File Analysis (Original, Damaged, Repaired):
```bash
python repair_analyzer.py \
  --original original_data.csv \
  --damaged damaged_data.csv \
  --repaired repaired_data.csv \
  --fs 1000 \
  --output-prefix repair_analysis_report
```

### For 2-File Analysis (Damaged vs Repaired):
```bash
python comparative_analyzer.py \
  --damaged damaged_data.csv \
  --repaired repaired_data.csv \
  --fs 1000 \
  --output-prefix comparison_report
```

### Generate Demo Data:
```bash
python repair_analyzer.py \
  --generate-demo \
  --fs 1000 \
  --duration 5 \
  --sensors 4 \
  --output-prefix demo_analysis
```

---

## Installation & Setup

### Requirements
- Python 3.7 or higher
- numpy
- pandas
- scipy
- matplotlib

### Install Dependencies
```bash
pip install numpy pandas scipy matplotlib
```

### Verify Installation
```bash
python3 -m py_compile repair_analyzer.py comparative_analyzer.py
echo "Installation successful if no errors appear above"
```

---

## Running repair_analyzer.py (3-File Mode)

This program analyzes structural repair quality by comparing original, damaged, and repaired vibration data.

### Basic Command
```bash
python repair_analyzer.py \
  --original original.csv \
  --damaged damaged.csv \
  --repaired repaired.csv \
  --fs 1000
```

### All Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `--original` | Yes | - | Path to original (baseline) accelerometer data CSV |
| `--damaged` | Yes | - | Path to damaged structure accelerometer data CSV |
| `--repaired` | Yes | - | Path to repaired structure accelerometer data CSV |
| `--fs` | Yes | - | Sampling frequency in Hz (e.g., 1000) |
| `--max-modes` | No | 5 | Maximum number of modes to extract |
| `--min-freq` | No | 1.0 | Minimum frequency to analyze (Hz) |
| `--max-freq` | No | 450.0 | Maximum frequency to analyze (Hz) |
| `--output-prefix` | No | repair_analysis_report | Prefix for output files |
| `--output-dir` | No | output | Directory for output files |
| `--generate-demo` | No | - | Generate synthetic demo data instead of loading CSV |
| `--duration` | No | 5 | Duration of demo data in seconds |
| `--sensors` | No | 4 | Number of sensors for demo data |

### Complete Example
```bash
python repair_analyzer.py \
  --original measurements/original_bridge.csv \
  --damaged measurements/damaged_bridge.csv \
  --repaired measurements/repaired_bridge.csv \
  --fs 1000 \
  --max-modes 8 \
  --min-freq 0.5 \
  --max-freq 100 \
  --output-prefix bridge_repair_analysis \
  --output-dir results/bridge_2025
```

### What This Does
1. **Loads and validates** all three CSV files
2. **Extracts modal parameters** (frequencies, mode shapes, damping) from each file
3. **Matches modes** across the three states
4. **Calculates repair quality** metrics
5. **Generates visualizations** (PDF with 6 plots)
6. **Produces detailed reports** (JSON with all metrics)

---

## Running comparative_analyzer.py (2-File Mode)

This program analyzes improvement from damaged to repaired without comparing to original.

### Basic Command
```bash
python comparative_analyzer.py \
  --damaged damaged.csv \
  --repaired repaired.csv \
  --fs 1000
```

### All Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `--damaged` | Yes | - | Path to damaged structure accelerometer data CSV |
| `--repaired` | Yes | - | Path to repaired structure accelerometer data CSV |
| `--fs` | Yes | - | Sampling frequency in Hz |
| `--max-modes` | No | 5 | Maximum number of modes to extract |
| `--min-freq` | No | 1.0 | Minimum frequency to analyze (Hz) |
| `--max-freq` | No | 450.0 | Maximum frequency to analyze (Hz) |
| `--output-prefix` | No | comparison_report | Prefix for output files |
| `--output-dir` | No | output | Directory for output files |
| `--generate-demo` | No | - | Generate synthetic demo data |
| `--seed` | No | 42 | Random seed for reproducible demo data |

### Complete Example
```bash
python comparative_analyzer.py \
  --damaged before_repair.csv \
  --repaired after_repair.csv \
  --fs 1000 \
  --max-modes 6 \
  --min-freq 1.0 \
  --max-freq 150 \
  --output-prefix repair_improvement_study \
  --output-dir analysis_results
```

---

## Input Data Format

### CSV File Requirements

**Format:** Plain text CSV with numeric columns only

**Example structure:**
```
col1,col2,col3,col4
0.0023,-0.0015,0.0031,-0.0008
0.0031,-0.0022,0.0045,-0.0012
0.0015,-0.0010,0.0023,-0.0006
...
```

**Requirements:**
- Minimum samples: 512 (for frequency resolution ≤ 1.0 Hz/bin)
- Minimum columns: 1 (can have multiple sensor channels)
- All numeric values (no headers or text)
- Floating point numbers (will be converted from integers)
- NO NaN or Inf values
- NO signal clipping (>0.1% at exact max value)

**Recommended specifications:**
- Samples: 2000-10000 (better frequency resolution)
- Sampling rate: 1000-5000 Hz (for civil structures)
- Duration: 2-10 seconds of continuous data
- Sensors: 3-8 channels (for good spatial distribution)

### Optional: Metadata JSON

Create `<filename>_meta.json` in same directory:
```json
{
  "structure": "Bridge - Main Span",
  "location": "Midspan",
  "repair_date": "2025-01-15",
  "damage_type": "Fatigue crack in main cable",
  "repair_method": "Cable replacement",
  "sensor_locations": ["North Anchor", "Center Span", "South Anchor", "Deck"],
  "notes": "Baseline measurement before repair work"
}
```

---

## Understanding Error Messages

The program now catches data quality issues BEFORE analysis. Here are common errors and fixes:

### 1. Sampling Rate Inadequate for Frequency Band
```
ERROR: Sampling Rate Inadequate for Frequency Band: max_freq=450.0 Hz exceeds 
safe limit (237.5 Hz). Nyquist frequency with fs=500 Hz is 250.0 Hz. Aliasing 
will occur and produce completely wrong frequencies.

FIX: Either (1) increase fs to >= 950 Hz, or (2) reduce max_freq to <= 237.5 Hz
```
**What to do:** Either re-sample your data at higher frequency or lower your analysis max frequency.

### 2. Frequency Resolution Too Coarse
```
ERROR: Frequency resolution too coarse: 2.44 Hz/bin. Current duration: 0.41 sec 
(410 samples). Need resolution <= 1.0 Hz, which requires 1000 samples (1.00 sec).

FIX: Increase data duration or reduce fs.
```
**What to do:** Collect longer duration data (more samples) or reduce sampling rate.

### 3. NaN values detected
```
ERROR: NaN values detected (data corruption or sensor dropout):
  • Column 'ch1': 5 NaN values at rows [50, 51, 52, 53, 54]
  • Column 'ch3': 1 NaN values at rows [200]

FIX: Check data source, file integrity, or use data cleaning tools.
```
**What to do:** Check your data source, verify CSV file integrity, or clean/interpolate NaN values.

### 4. Signal Clipping Detected
```
ERROR: Signal Clipping Detected at column 0. 27 samples (2.70%) are at maximum 
amplitude 1.000000e+00. ADC appears to be saturated. Clipped signals produce 
spurious peaks and wrong mode identification.

FIX: Reduce excitation level, check sensor calibration, or increase ADC range.
```
**What to do:** Re-collect data with lower excitation level or check sensor settings.

### 5. Insufficient Data Duration for Damping Estimation
```
ERROR: Insufficient Data Duration for Damping Estimation. Current: 5.0 cycles 
at 1.0 Hz. With only 5000 samples at 1000 Hz = 5.00 sec. Minimum needed: 
10 cycles = 10.00 sec.

FIX: Increase data acquisition duration.
```
**What to do:** Collect data for at least 10 seconds to capture enough damping cycles.

### 6. Multi-Channel Synchronization Issue Detected
```
ERROR: Multi-Channel Synchronization Issue Detected. Peak frequencies appear 
at different FFT bins: [100, 110, 105]. This suggests channels are sampled 
asynchronously. Mode shapes will be corrupted.

FIX: Ensure all sensors are sampled simultaneously with the same clock.
```
**What to do:** Re-configure your data acquisition system to use synchronized sampling.

### 7. Clock drift detected
```
ERROR: Clock drift detected. Expected fs=1000.0 Hz, but measured=980.0 Hz 
(drift: 2.00%). Maximum tolerance is 2%.

FIX: Check clock synchronization or recalibrate sampling rate.
```
**What to do:** Recalibrate your sampling rate or re-acquire data with better clock synchronization.

---

## Parameter Guide

### Sampling Frequency (`--fs`)
- **Critical:** Must be at least 2× the highest frequency you want to analyze
- **Recommended:** 1000-2000 Hz for civil structures
- **Minimum:** 100 Hz
- **Example:** For 100 Hz max analysis, use fs ≥ 200 Hz

### Maximum Modes (`--max-modes`)
- **Default:** 5 (suitable for most structures)
- **Range:** 1-20
- **Recommendation:** Use 5-8 for civil structures

### Frequency Range (`--min-freq`, `--max-freq`)
- **Default min:** 1.0 Hz (suitable for bridges, buildings)
- **Default max:** 450.0 Hz (suitable for small structures)
- **Civil structures:** Usually 0.1-50 Hz
- **Mechanical structures:** Usually 10-500 Hz

### Output Directory (`--output-dir`)
- Creates directory if it doesn't exist
- Must have write permissions
- Default: `output/` in current directory

---

## Output Files

### Generated Files

#### 1. Visualizations (PDF)
`{output_prefix}_plots.pdf` - 6-page document with:
- Frequency comparison bar chart
- Frequency response spectra
- Mode shapes comparison
- Damping ratio comparison
- Quality metrics summary
- Per-mode analysis

#### 2. Report (JSON)
`{output_prefix}_report.json` - Complete technical data:
```json
{
  "overall_score": 0.87,
  "interpretation": "Very Good - Highly Effective Repair",
  "breakdown": {
    "frequency_recovery": 0.92,
    "mode_shape_match": 0.81,
    "damping_recovery": 0.79
  },
  "per_mode_analysis": [
    {
      "mode": 1,
      "frequency_recovery": 0.95,
      "mac_value": 0.88,
      "damping_recovery": 0.85
    }
  ]
}
```

#### 3. Summary Report (Text)
`{output_prefix}_summary.txt` - Human-readable summary

---

## Troubleshooting

### Problem: "File not found" error
```
Solution: Ensure CSV file path is correct and file exists
  ls -la your_file.csv  # Check if file exists
  pwd                   # Verify current directory
```

### Problem: "Only X samples, need at least 512"
```
Solution: Your data is too short. Collect longer duration:
  Current: 100 ms → Need: 512+ ms (at least 0.5+ seconds)
  Recommendation: Use 2-10 seconds of data
```

### Problem: "Frequency resolution too coarse"
```
Solution: Increase data duration:
  Current: 500 samples at 1000 Hz = 0.5 sec, resolution = 2.0 Hz/bin
  Need: 1000+ samples at 1000 Hz = 1+ sec, resolution ≤ 1.0 Hz/bin
  
  Fix options:
  1. Increase duration to 1 second (keep fs=1000)
  2. Increase duration to 2 seconds for better resolution
```

### Problem: "Signal Clipping Detected"
```
Solution: Reduce measurement intensity or check ADC range:
  1. Lower vibration excitation level
  2. Check sensor gain settings
  3. Verify ADC range is appropriate for expected signal
```

### Problem: Program hangs or takes very long
```
Solution: Check system resources:
  1. Your data file might be too large (>1 GB)
  2. Try with smaller data file first
  3. Check available RAM: free -h
  4. If normal data, may need time (large FFT, ~1 min for 1 million samples)
```

### Problem: "No valid matched modes"
```
Solution: Original and repaired structures are too different:
  1. Check that you're analyzing same structure type
  2. May need more modes to match
  3. Verify --min-freq and --max-freq are appropriate
```

---

## Examples

### Example 1: Simple Bridge Analysis

**Data:** 3 CSV files, each with 5000 samples at 1000 Hz (5 seconds), 4 sensors

```bash
# Create output directory
mkdir -p bridge_analysis

# Run analysis
python repair_analyzer.py \
  --original bridge_baseline.csv \
  --damaged bridge_cracked.csv \
  --repaired bridge_repaired.csv \
  --fs 1000 \
  --max-modes 6 \
  --min-freq 0.1 \
  --max-freq 50 \
  --output-prefix bridge_repair \
  --output-dir bridge_analysis

# Check results
ls -la bridge_analysis/
open bridge_analysis/bridge_repair_plots.pdf
cat bridge_analysis/bridge_repair_summary.txt
```

### Example 2: Machine Component Testing

**Data:** 2 CSV files with 10000 samples at 5000 Hz (2 seconds), 2 sensors

```bash
python comparative_analyzer.py \
  --damaged pump_damaged.csv \
  --repaired pump_repaired.csv \
  --fs 5000 \
  --max-modes 4 \
  --min-freq 10 \
  --max-freq 500 \
  --output-prefix pump_repair_comparison
```

### Example 3: Using Demo Data

**No CSV files needed - generates synthetic data:**

```bash
# Generate demo analysis
python repair_analyzer.py \
  --generate-demo \
  --fs 1000 \
  --duration 10 \
  --sensors 4 \
  --output-prefix demo_results

# Check generated demo data
ls -la demo_results/
```

### Example 4: Batch Processing

**Process multiple datasets:**

```bash
#!/bin/bash
for i in 1 2 3 4 5; do
  python repair_analyzer.py \
    --original test_$i/original.csv \
    --damaged test_$i/damaged.csv \
    --repaired test_$i/repaired.csv \
    --fs 1000 \
    --output-prefix results/test_$i \
    --output-dir results
done
```

---

## Tips & Best Practices

1. **Always start with demo data** to verify setup works
2. **Collect at least 2-10 seconds** of continuous data for good frequency resolution
3. **Use sampling rate 10-20× highest frequency** of interest for safety margin
4. **Check metadata JSON** if available to understand data source
5. **Review error messages carefully** - they tell you exactly how to fix issues
6. **Keep original CSV files** - don't modify them during analysis
7. **Archive results** with metadata about structure and repair work

---

## Getting Help

If you encounter issues:
1. Read the error message carefully - it explains the problem and fix
2. Check [Understanding Error Messages](#understanding-error-messages) section
3. Verify input data meets [Input Data Format](#input-data-format) requirements
4. Try with demo data: `--generate-demo` to verify installation
5. Check system resources: disk space, RAM, file permissions

---

## Version Information

- **Program Version:** 1.0
- **Last Updated:** December 2025
- **Python Requirement:** 3.7+
- **Dependencies:** numpy, pandas, scipy, matplotlib
- **Validation Level:** Production-grade with comprehensive data quality checks

---

End of User Guide
