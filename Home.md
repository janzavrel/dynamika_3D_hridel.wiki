# Spatial body problem, direct dynamics of the body

## Cardan angles transform, the cosine matrix
$$ S_{CA}=S_{\varphi_x}(\varphi_x) S_{\varphi_y}(\varphi_y) S_{\varphi_z}(\varphi_z) $$

## Matrix of angular velocities
$$ ^2\Omega_{CA} = S_{CA}^{-1} \dot S_{CA}  $$ 

$$ ^2\Omega_{CA} = 
 \left[
 \begin{array}{ccc}
   0 &-\omega_z &\omega_y\\
   \omega_z &0 &-\omega_x\\
   -\omega_y &\omega_x &0\\
 \end{array}
 \right]
$$

## Cardan kinematic equations in system 2

$$ ^2\omega_x=\dot\varphi_y sin(\varphi_z) + \dot\varphi_x cos(\varphi_y) cos(\varphi_z) $$

$$ ^2\omega_y=\dot\varphi_y cos(\varphi_z) - \dot\varphi_x cos(\varphi_y) sin(\varphi_z) $$

$$ ^2\omega_z=\dot\varphi_z + \dot\varphi_x sin(\varphi_y) $$

$$ ^2\alpha_x=\ddot\varphi_y sin(\varphi_z) + \ddot\varphi_x cos(\varphi_y) cos(\varphi_z) + \dot\varphi_y \dot\varphi_z cos(\varphi_z) - \dot\varphi_x \dot\varphi_y cos(\varphi_z) sin(\varphi_y) - \dot\varphi_x \dot\varphi_z cos(\varphi_y) sin(\varphi_z) $$

$$ ^2\alpha_y=\ddot\varphi_y cos(\varphi_z) - \dot\varphi_y \dot\varphi_z sin(\varphi_z) - \ddot\varphi_x cos(\varphi_y) sin(\varphi_z) - \dot\varphi_x \dot\varphi_z cos(\varphi_y) cos(\varphi_z) + \dot\varphi_x \dot\varphi_y sin(\varphi_y) sin(\varphi_z) $$

$$ ^2\alpha_z=\ddot\varphi_z + \ddot\varphi_x sin(\varphi_y) + \dot\varphi_x \dot\varphi_y cos(\varphi_y) $$


## Cardan kinematic equations in system 1

$$ ^1\Omega = S_{CA} {^2\Omega} S_{CA}^{-1} = S_{CA} {^2\Omega} S_{CA}^{T}$$

$$ ^1\omega_x=\dot\varphi_x + \dot\varphi_z sin(\varphi_y) $$

$$ ^1\omega_y=\dot\varphi_y cos(\varphi_x) - \dot\varphi_z cos(\varphi_y) sin(\varphi_x) $$

$$ ^1\omega_z=\dot\varphi_y sin(\varphi_x) + \dot\varphi_z cos(\varphi_y) cos(\varphi_x) $$

## Euler dynamic equations in system 2

$$ ^2I {^2\alpha} + {^2\omega} \times {^2I} {^2\omega} = {^2M} $$

$$ I_x \alpha_x - D_{xz} \alpha_z - D_{xy} \alpha_y + \omega_x (D_{xy} \omega_z - D_{xz} \omega_y) - \omega_y (D_{yz} \omega_y + I_y \omega_z) + \omega_z (D_{yz} \omega_z + I_z \omega_y) = M_x $$

$$ I_y \alpha_y - D_{yz} \alpha_z - D_{xy} \alpha_x - \omega_y (D_{xy} \omega_z - D_{yz} \omega_x) + \omega_x (D_{xz} \omega_x + I_x \omega_z) - \omega_z (D_{xz} \omega_z + I_z \omega_x) = M_y $$

$$ I_z \alpha_z - D_{yz} \alpha_y - D_{xz} \alpha_x + \omega_z (D_{xz} \omega_y - D_{yz} \omega_x) - \omega_x (D_{xy} \omega_x + I_x \omega_y) + \omega_y (D_{xy} \omega_y + I_y \omega_x) = M_z$$


## Computation scheme of simulation of direct dynamics

a) Express the angular velocity in coordinates of system 2

$$ ^2\alpha = ^2I^{-1}({^2M} - {^2\omega} \times {^2I} {^2\omega}) $$

b) Transform the angular acceleration vector into the physical coordinates of system 1 

$$ \alpha = ^1\alpha = S_{CA} {^2\alpha} $$

c) Do the time integration of angular accelerations in system 1

$$ \omega = \int\alpha dt $$

d) Do the time integration of cardan kinematics equations

$$ \left[
 \begin{array}{ccc}
   \dot\varphi_x\\
   \dot\varphi_y\\
   \dot\varphi_z\\
 \end{array}
 \right] =
 \left[
 \begin{array}{ccc}
 1 &0 &\sin\varphi_y\\
 0 &\cos\varphi_x &-\cos\varphi_y\sin\varphi_x\\
 0 &\sin\varphi_x &\cos\varphi_y\cos\varphi_x\\
 \end{array}
 \right]^{-1} 
 \left[
 \begin{array}{ccc}
   \omega_x\\
   \omega_y\\
   \omega_z\\
 \end{array}
 \right]$$ 







