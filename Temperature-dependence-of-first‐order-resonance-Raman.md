Here, we will focus on the Stokes Raman process, for which a phonon is created. A similar formalism can be applied to the anti-Stokes Raman process [Ref. Barros and Dresselhaus, PRB 90, 035443 (2014)].

In Stokes Raman, there are three possible time orderings for the electron-photon and electron-phonon interactions, which will relevantly contribute to the Raman scattering intensity. As shown in Figure below, three Raman processes, including:
- **(lpl)**: photon absorption – phonon emission – photon creation
- **(llp)**: photon absorption – photon emission – phonon creation
- **(pll)**: phonon creation – photon absorption – photon emission

For each Raman process, there are contributions from both electron and hole processes. It is noted that the hole process can be interpreted exactly as the electron process, but exchanging the electron for a hole and inverting the sign of the energy.

In most common scenarios, the resonance Raman intensity can be interpreted as arising from a single resonant transition between an occupied and an unoccupied electronic state of the system. In such cases, only the (lpl) process will be relevant for the Raman intensity, and for this reason, it is unnecessary to consider the other two terms. In the case of the molecule interacting with the surface (or doping), the resonance Raman process can involve more than two different electronic states, and thus, all the time-ordered processes need to be taken into account. 

The Raman tensors for (lpl), (llp), and (pll) are given by:
```math
\mathcal{R}^{(lpl)}(\nu) = \sum_\mathbf{k}\sum_{i,m',m}
\chi\frac{\mathcal{D}_{im'}(\mathbf{k})\mathcal{M}_{m'm}(\mathbf{k},\nu)\mathcal{D}_{mi}(\mathbf{k})}
{[\Delta E_{m'i}(\mathbf{k})+\hbar\omega(\nu)-E_L][\Delta E_{mi}(\mathbf{k})-E_L]F}
+\zeta\frac{\mathcal{D}_{mm'}(\mathbf{k})\mathcal{M}_{im'}(\mathbf{k},\nu)\mathcal{D}_{m'i}(\mathbf{k})}
{[\Delta E_{m'm}(\mathbf{k})+\hbar\omega(\nu)-E_L][\Delta E_{m'i}(\mathbf{k})-E_L]F}
```
```math
\mathcal{R}^{(llp)}(\nu) = \sum_\mathbf{k}\sum_{i,m',m}
\chi\frac{\mathcal{M}_{im'}(\mathbf{k},\nu)\mathcal{D}_{m'm}(\mathbf{k})\mathcal{D}_{mi}(\mathbf{k})}
{[\Delta E_{mi}(\mathbf{k})-E_L][\Delta E_{m'i}(\mathbf{k})-\hbar\omega(\nu)]F}
+\zeta\frac{\mathcal{M}_{m'm}(\mathbf{k},\nu)\mathcal{D}_{im}(\mathbf{k})\mathcal{D}_{m'i}(\mathbf{k})}
{[\Delta E_{m'i}(\mathbf{k})-E_L][\Delta E_{m'm}(\mathbf{k})-\hbar\omega(\nu)]F}
```
```math
\mathcal{R}^{(pll)}(\nu) = \sum_\mathbf{k}\sum_{i,m',m}
\chi\frac{\mathcal{D}_{im'}(\mathbf{k})\mathcal{D}_{m'm}(\mathbf{k})\mathcal{M}_{ki}(\mathbf{k},\nu)}
{[\Delta E_{m'i}(\mathbf{k})+\hbar\omega(\nu)-E_L][\Delta E_{mi}(\mathbf{k})+\hbar\omega(\nu)]F}
+\zeta\frac{\mathcal{D}_{mm'}(\mathbf{k})\mathcal{D}_{im}(\mathbf{k})\mathcal{M}_{m'i}(\mathbf{k},\nu)}
{[\Delta E_{m'm}(\mathbf{k})+\hbar\omega(\nu)-E_L][\Delta E_{m'i}(\mathbf{k})+\hbar\omega(\nu)]F}
```
where $\Delta E_{mi}= E_m - E_i + i\gamma$ is the energy diﬀerence between two states with a decay forward in time (i.e., $i\gamma$), where $\gamma$ is the finite lifetime of the excited states, $F=E_L(E_L-\hbar\omega(\nu))$ is a correction factor since Raman intensity in the resonant condition is inversely proportional to the fourth power of the wavelength of the scattered light (i.e. $I_\text{Raman}\propto 1/\omega_L^4$ [Ref. Loudon, Adv. Phys. 13, 423-482 (1964)]), $i$, $m'$, and $m$ are the inital (final) state, intermediate state, and scattered state, $\chi$ and $\zeta$ are the factor for the electron and hole processes, which are difined by
```math
\chi =
  \begin{cases}
    \sqrt{n_q+1}f_i(1-f_m)(1-f_{m'})       & \quad \text{if } i \neq m \neq m'\\
    \sqrt{n_q+1}f_i(1-f_m)  & \quad \text{if } m' = m \text{ or } i = m \text{ or } i = m'
  \end{cases}
```
```math
\zeta =
  \begin{cases}
    \sqrt{n_q+1}f_if_m(1-f_{m'})       & \quad \text{if } i \neq m \neq m'\\
    0  & \quad \text{if } m' = m \text{ or } i = m \text{ or } i = m'
  \end{cases}
```
where $f_i= 1/[e^{(E_i-E_F)/k_BT}+1]$ is the Fermi Dirac distribution of the state $i$, and $n_q = 1/[e^{\hbar\omega(\nu)/k_BT}-1]$ is the Bose Einstein distribution for phonon at mode $\nu$, where $T$ is the temperature, $E_F$ is the Fermi energy, and $k_B$ is the Boltzmann constant.

In the equation of the Raman tensor, the first term can be interpreted in terms of electron-phonon scattering and the second in terms of hole-phonon scattering. 

The total Raman tensor is given by
```math
\mathcal{R}(\nu) = \mathcal{R}^{(lpl)}(\nu) + \mathcal{R}^{(llp)}(\nu) + \mathcal{R}^{(pll)}(\nu)
```

For $T= 0$ K and $E_F = 0$ for the semiconductor, we have $\chi = 1$ and $\zeta = 0$. Thus, only the electron process contributes to the Raman intensity.

<img width="800" height="" alt="image" src="https://github.com/user-attachments/assets/c041725f-aa8d-4a10-a192-2a65c642e3ad" />
