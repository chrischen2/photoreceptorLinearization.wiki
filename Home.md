The **biophysModel.m** function offers two modes of simulating the photoreceptor's response: a detailed biophysical model that uses differential equations to model various cellular processes and a simplified linear model for approximations under certain conditions.
see [Angueyra 2022](https://www.jneurosci.org/content/42/7/1254)
# Photoreceptor Model Equations

The photoreceptor model is described by the following differential equations:

1. **Rhodopsin Activity (R):**
   $$\frac{dR}{dt} = -\sigma R + \Gamma \cdot \text{Stimulus}$$
* Where $R$ is the rhodopsin activity, $\sigma$ is the decay rate of rhodopsin activity, $\Gamma$ is a scaling factor for the stimulus, and Stimulus represents the light stimulus at time $t$.

2. **Phosphodiesterase (PDE) Activity ($P$):**
$$\frac{dP}{dt} = R + \eta - \phi P$$

   * Where $P$ is the phosphodiesterase activity, $R$ is the rhodopsin activity, $\eta$ is the rate constant for phosphodiesterase activation, and $\phi$ is the decay rate of phosphodiesterase activity.

3. **cGMP Concentration (G):**
   $$\frac{dG}{dt} = S - P \cdot G$$
  * Where $G$ is the cGMP concentration, $S$ is the synthesis rate by guanylate cyclase ($GC$), The synthesis rate $S$ is given by:
   $$S = \frac{S_{max}}{1 + \left(\frac{C}{K_{GC}}\right)^{m}}$$
   Here, $S_{max}$ is the maximum value of $S$, $C$ is the calcium concentration, $K_{GC}$ is the hill affinity for the cyclase, and $\text{m}$ is the cooperativity coefficient for the cyclase.

4. **Calcium Concentration (C):**
   $$\frac{dC}{dt} = \text{q} \cdot I(t)- \beta C$$
* Where $C$ is the calcium concentration, $\text{q}$ is a scaling factor derived from steady-state conditions, $\beta$ is the rate constant for calcium extrusion by $Na^{+}/K^{+}, Ca^{2+}$ exchanger, $I(t)$ is the photoreceptor outer segment current carried by cGMP-gated channels, described below:
5. **Photoreceptor Current Response:**
   $$I(t) = k \cdot G^n$$
* Where $I(t)$ is the output photoreceptor current, $k$ is a constant relating cGMP to current, $G$ is the cGMP concentration, and $n$ is the cooperativity for the cGMP-current relation.


# Linear Model Equations
The linear models used to generate the target response were obtained by fitting a parameterized linear filter to the response of the full model to low-contrast Gaussian noise (see [Angueyra and Rieke 2013](https://www.nature.com/articles/nn.3534)). The filter is defined as:
$$I(t) = a \left(\frac{t}{\tau_{D}}\right)^{3} \cdot \exp\left(-\frac{t}{\tau_{R}}\right)/\left( 1+\left(\frac{t}{\tau_{D}}\right)^{3}\right)$$
whereas $a$ is the scaling factor, $\tau_D$ and $\tau_R$ are decay and rising time constants respectively. 

## Mathematical Formulation of the Inverted Photoreceptor Model

### Conversion from Photoreceptor Current Response to cGMP and Calcium Concentrations
- **compute target cGMP**: Converts the photoreceptor current response to cGMP concentration.
$$G(t) = \left( -\frac{I(t)}{k} \right)^{\frac{1}{h}}$$
   whereas, $G(t)$ is the target cGMP concentration, $I(t)$ is the photoreceptor current response, as described above, $k$ is a constant relating cGMP to current, and $h$ is the cooperativity for the cGMP-current relation

- **compute target Calcium concentration**: Calculates the calcium concentration from the current response.
  $$C(t)= -\cdot \mathcal{F}^{-1}\left( \mathcal{F}(\text{I(t)}) \cdot \mathcal{F}(\text{calciumFilter}) \right)$$
  where `q` is the conversion factor from current to calcium, $C(t)$ is the target calcium concentration and `calciumFilter` is the exponential decay based on the `beta` parameter as described below. $\mathcal{F}$ and $\mathcal{F}^{-1}$ denote the Fourier transform and its inverse, respectively.

- **Calcium Filter**: Models the dynamics of calcium concentration.
   $$\text{calciumFilter} = q \cdot e^{-\tau \cdot \beta}$$ 
where $\beta$ is a model parameter related to the rate of calcium removal, $\Delta t$ is the time interval at which measurements are taken, and `t` is the time vector.

### Derive the Synthesis Rate 
  $$\text{S} = \frac{S_{Max}}{1 + \left( \frac{C(t)}{K_{GC}} \right)^{m}}$$
  where $S_{Max}$ is the maximum synthesis rate as described above, $C(t)$ is the target calcium concentration, $K_{GC}$ is the hill affinity for the cyclase, and $m$ is the cooperativity coefficient for the cyclase.

### Target PDE Calculation
- **PDE Activity**: Calculates the PDE activity from cGMP and synthesis rate.
  $$P(t) = \frac{S(t) - \frac{d}{dt}G(t)}{G(t)} - \frac{\eta}{\phi} $$
  where $P(t)$ is the target PDE concentration, and `eta` and `phi` are model parameters as described above.

### Stimulus Estimation
- **Estimated Stimulus**: Inverts the model to estimate the original stimulus.
  $$Stim_{estimated} = \mathcal{F}^{-1}\left( \frac{\mathcal{F}(P(t))}{\mathcal{F}(\text{opsinFilter}) \cdot \mathcal{F}(\text{pdeFilter})} \right) $$
  where `opsinFilter` and `pdeFilter` are the impulse responses of the opsin and PDE stages of the phototransduction cascade.

- **Opsin Filter**: Represents the impulse response from the stimulus to opsin activity.
  $$\text{opsinFilter} = \gamma \cdot e^{-\tau \cdot \sigma}$$
  where $\gamma$ and $\sigma$ are model parameters described abobe

- **PDE Filter**: Describes the impulse response from opsin activity to PDE activity.
  $$\text{pdeFilter} = e^{-\tau \cdot \phi}$$
  where $\phi$ is a model parameter described above
