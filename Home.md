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

$$ ^2\omega_x=\dot\varphi_y*sin(\varphi_z) + \dot\varphi_x*cos(\varphi_y)*cos(\varphi_z) $$

$$ ^2\omega_y=\dot\varphi_y*cos(\varphi_z) - \dot\varphi_x*cos(\varphi_y)*sin(\varphi_z) $$

$$ ^2\omega_z=\dot\varphi_z + \dot\varphi_x*sin(\varphi_y) $$




