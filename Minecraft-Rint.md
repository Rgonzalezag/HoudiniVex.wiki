<img width="782" height="601" alt="minecraft" src="https://github.com/user-attachments/assets/dc8c736e-290a-4817-88c3-379d27ecd4a0" />
<img width="395" height="412" alt="minecraft2" src="https://github.com/user-attachments/assets/62570a80-9ed4-45b2-8738-8660a9144031" />

///Snap a cuadrilla , usar en point

float step = 1.0;

// Snap en XZ (plano horizontal)
@P.x = rint(@P.x / step) * step;
@P.z = rint(@P.z / step) * step;

// Si también quieres snap en Y, activa esta línea:

@P.y = rint(@P.y / step) * step;
