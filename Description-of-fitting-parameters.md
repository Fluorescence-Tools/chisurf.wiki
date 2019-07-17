
## Convolution parameters

| Parameter name | Abbreviation | Description | Type | Recommendation |
|----------------------------------------------------------------------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Convolution type | - | In the periodic mode the model is periodically convolved with the instrument response function (IRF) (imported at high laser repetition rates). In the "exp" mode (faster) the model is only convolved once.  | Selector | For most cases the periodic mode is recommended. At low repetition rates (4-8 MHz) and short fluorescence lifetimes the "exp" mode can be used. |
| Repetition rate | r[MHz] | The repetition rate of the laser | float | Determined by the measurement settings. |
| Fluorescence decay bin width | dt | The bin width between the counting channels | float | Determined by the instrument and the measurements settings (fixed) |
| Dark counts / background of the instrument response function (IRF) | lb | The instrument response function may have a background that should be subtracted before convolution. The parameter lb is the number of counts that is subtracted in each counting channel of the IRF. | float | Depends on the count rate when of the IRF measurement |
| Start of convolution | start | The starting channel of the convolution. All detection channels in the IRF prior this channel are not considered. | float | Depends on the IRF. In some IRFs there may be a reflection visible that can be masked. |
| Stop of convolution | stop | The stop channel of the convolution. All channel after this channel are not considered. | float | Depends on the IRF. Ideally, the model can be convolved with the entire IRF. |
| Number of detected excited molecules at the time point of excitation | n0 | The number of detected molecules that were initially excited. | float | If this value is fixed, the area of the model fluorescence decay is matched to the experimental decay. This behavior is recommended for standard analysis. |
| Time shift of the IRF | ts | Due to differences in the count rate when measuring the IRF and the fluorescence decay, the IRF can be shifted. This parameter shifts the IRF. The number corresponds to the number of channels. | float | This number should be determined by the fit. |

## Nuisance parameters

