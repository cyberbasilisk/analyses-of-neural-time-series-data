## Analyses Of Neural Time Series Data
Analysis methods applied to neural / EEG time series data.

### Time Domain

An **Event Related Potential** is a measured brain response that provides evidence of a link between brain electrical activity and a specific stimulus. 

[erp](erp.ipynb) demonstrates extraction of the Event Related Potential using sample data from the [V1 Laminar](datasets/v1_laminar.mat) dataset. 

### Frequency Domain

A **Static Power Spectra** highlights active frequencies in a signal. It gives an idea of which frequency or frequencies are most dominant in the signal. It may also help in identifying some signal artifacts / anomalies. 

[pow_spect](pow_spect.ipynb) demonstrates the extraction of Static Power Spectra using sample data from the [V1 Laminar](datasets/v1_laminar.mat) dataset. 

The Event Related Potential highlights information about data in the Time Domain. It allows a researcher to track common features of data across trials and/or channels. The Static Power Spectra allows the identification of feature within data in the frequency domain.

### Time-Frequency

**Time-Frequency** plots however, present features across both the Time domain and the Frequency domain. A Time-Frequency power plot for instance, will highlight not only the frequencies which exhibit power, but also the time points at which these power bursts occur. There are multiple methods of extracting Time-Frequency information from data.

[time_freq_power_via_freq_mul](time_freq_power_via_freq_mul.ipynb) demonstrates the extraction of Time-Frequency Power via Frequency Domain Multiplication.

[time_freq_via_filt_hilb](time_freq_via_filt_hilb.ipynb) demonstrates Time-Frequency Power extraction via the Filter-Hilbert method, using data from the [sampleEEGdata](datasets/sampleEEGdata.mat) dataset.

[time_freq_baseline_power](time_freq_baseline_power.ipynb) demonstrates the extraction of Time-Frequency Baseline Power. This is power relative to a window of time before stimulus.

### Synchronization

**Inter-Site Phase Clustering** is a measure of synchronicity / connectivity between two populations of neurons. It quantifies the phase difference between channels / electrodes. ISPC values range from 0 to 1, with 1 signifying strong connectivity and 0 indicating absent or no connectivity. As demonstrated in [ispc](ispc.ipynb).

**Phase Lag Index (PLI)** is an alternative measure of synchronicity / connectivity. It runs from 0 to 1. A major motivation for using PLI is that, it is unaffected by Volume Conduction. Volume Conduction occurs when multiple sensors pick up activity from the same source / population of neurons. PLI achieves this by ignoring zero-value phase lags between channels. It is important to note, however, that not all zero-value phase lags are a result or feature of Volume Conduction. Demonstrated in [phase_lag_index](phase_lag_index)
