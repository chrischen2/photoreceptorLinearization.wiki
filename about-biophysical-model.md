The **biophysModel.m** function offers two modes of simulating the photoreceptor's response: a detailed biophysical model that uses differential equations to model various cellular processes and a simplified linear model for approximations under certain conditions.
see [Angueyra 2022](https://www.jneurosci.org/content/42/7/1254)
# Photoreceptor Model Equations

The photoreceptor model is described by the following differential equations:

1. **Rhodopsin Activity (R):**
   $$\frac{dR}{dt} = -\sigma R + \Gamma \cdot \text{Stimulus}(t)$$
* Where $P$ is the phosphodiesterase activity, $R$ is the rhodopsin activity, η is the rate constant for phosphodiesterase activation, and 
ϕ is the decay rate of phosphodiesterase activity.

2. **Phosphodiesterase (PDE) Activity ($P$):**
$$\frac{dP}{dt} = R + \eta - \phi P$$

   * Where $P$ is the phosphodiesterase activity, $R$ is the rhodopsin activity, $\eta$ is the rate constant for phosphodiesterase activation, and $\phi$ is the decay rate of phosphodiesterase activity.

3. **cGMP Concentration (G):**
   $$\frac{dG}{dt} = S - P \cdot G$$
  * Where $G$ is the cGMP concentration, $S$ is the synthesis rate by guanylate cyclase ($GC$), and $P$ is the phosphodiesterase (PDE) activity. The synthesis rate $S$ is given by:
   $$S = \frac{S_{max}}{1 + \left(\frac{C}{K_{GC}}\right)^{m}}$$
   Here, $S_{max}$ is the maximum value of $S$, $C$ is the calcium concentration, $K_{GC}$ is the hill affinity for the cyclase, and $\text{m}$ is the cooperativity coefficient for the cyclase.

4. **Calcium Concentration (C):**
   $$\frac{dC}{dt} = \text{q} \cdot I(t)- \beta C$$
* Where $C$ is the calcium concentration, $\text{q}$ is a scaling factor derived from steady-state conditions, $\beta$ is the rate constant for calcium extrusion by $Na^{+}/K^{+},Ca^{2+}$ exchanger, $I(t)$ is the photoreceptor outer segment current carried by cGMP-gated channels, described below:
5. **Photoreceptor Current Response:**
   $$I(t) = k \cdot G^h$$
* Where $I(t)$ is the output photoreceptor current, $k$ is a constant relating cGMP to current, $G$ is the cGMP concentration, and $h$ is the cooperativity for the cGMP-current relation.
