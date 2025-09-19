Each state variable is associated with equations of the form:

$$
S_{t+1} = \Phi_S (S_{t+1}, E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

Lagged state variables are also useable. They need to be identified as such using a sub-type of the `state variable`, being `lagged state variable`.

Examples:

