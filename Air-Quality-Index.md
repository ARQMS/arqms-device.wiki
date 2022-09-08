> **NOTE:** The Air Quality Index (AQI) is calculated with custom algorithm which uses temperature and humidity. In future, a more complex formula will be 
> used which is calcualted with [BOSCH BSEC](https://www.bosch-sensortec.com/software-tools/software/bsec/) Software and includes
> CO2 concentration and other advanced values.

## AQI
The AQI represents a value between 0 (POOR) and 1 (GOOD). The HumiDevice supports three Quality Indicator LEDs so we map the AQI for three categories:
* GOOD
* MOD
* POOR


In version **0.1** the following formula is used. It has no science background is and implemented as simple show case:

$$
\text{aqi}(\vartheta, \varphi) = e^{-\alpha ((\sigma - \vartheta)^2 - \beta((\rho - \varphi)^2)}
$$

$$ 
\begin{align*}
\vartheta &\qquad \text{Temperature} \\
\varphi &\qquad \text{Humidity}\\
\alpha, \beta &\qquad \text{Koeffizienten}\\
\sigma &\qquad \text{Target Temperature}\\
\rho &\qquad \text{Target Humidity}\\
\end{align*}
$$

![grafik](https://user-images.githubusercontent.com/4846634/189052386-2ff85296-bf83-4686-a30e-2cef0c028bc3.png)
