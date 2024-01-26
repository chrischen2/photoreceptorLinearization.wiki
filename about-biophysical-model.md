The **BiophysModel** function offers two modes of simulating the photoreceptor's response: a detailed biophysical model that uses differential equations to model various cellular processes and a simplified linear model for approximations under certain conditions.


# Photoreceptor Model Equations

The photoreceptor model is described by the following differential equations:

1. **Rhodopsin Activity (R):**
   $\frac{dR}{dt} = -\sigma R + \Gamma \cdot \text{Stimulus}(t)$
* Where $P$ is the phosphodiesterase activity, $R$ is the rhodopsin activity, η is the rate constant for phosphodiesterase activation, and 
ϕ is the decay rate of phosphodiesterase activity.