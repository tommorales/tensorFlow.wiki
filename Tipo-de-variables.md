TensorFlow acepta los siguientes tipo de variables:

### Placeholder
Se define como: **tf.placeholder(dtype, shape=None, name=None)**

La variable asociada no es un valor específico, sino lo que en TensorFlow se llama placeholder, un valor que damos de entrada cuando le pidamos a TensorFlow ejecutar un cálculo.

**Ejemplo:**
tf.placeholder("float", [None,4])

Tensor 2D de números de coma flotante, con una forma [None, 4], donde *None* significa que la dimensión puede ser de cualquier longitud.



