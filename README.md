# Fórmula de Euler: Síntesis de Sinusoides

Simulador web interactivo que muestra cómo una **sinusoide real** se construye sumando **dos exponenciales complejas conjugadas** que giran en sentidos opuestos. Conecta tres vistas de la misma señal: los fasores en el plano complejo, la forma de onda en el tiempo y el espectro bilateral.

Pensado como apoyo para **TEL231 – Sistemas de Telecomunicaciones** (USM), pero sirve para cualquier curso de señales y sistemas.

**▶ Demo en línea:** https://manueldelahoz.github.io/euler-sintesis-de-sinusoides/

![Captura del simulador en modo seno](docs/captura.png)

---

## Conceptos que muestra

- **Identidad de Euler:** $e^{j\theta} = \cos\theta + j\sin\theta$.
- **Síntesis de una sinusoide real** a partir de dos fasores conjugados:

$$
A\cos(2\pi f t + \varphi) = \underbrace{\tfrac{A}{2}e^{j\varphi}}_{c_{+1}}\,e^{j2\pi f t} + \underbrace{\tfrac{A}{2}e^{-j\varphi}}_{c_{-1}}\,e^{-j2\pi f t}
$$

- **Cancelación de las partes imaginarias:** z₊ y z₋ tienen partes imaginarias opuestas, así que la suma siempre es real.
- **Frecuencias negativas:** z₊ gira a +f (sentido antihorario) y z₋ a −f (sentido horario).
- **Operador ±j como rotación de 90°:** el paso de coseno a seno, $\sin(2\pi f t) = -\tfrac{j}{2}e^{j2\pi f t} + \tfrac{j}{2}e^{-j2\pi f t}$, se ve como una rotación animada de los fasores.
- **Espectro bilateral y simetría conjugada:** $c_{-1} = c_{+1}^{*}$. La magnitud |cₖ| = A/2 es par y la fase ∠cₖ = ±φ es impar.

## Características

- **Plano complejo:**
  - Fasores z₊ (índigo), z₋ (rosa) y su suma x(t) (verde), con suma **cabeza-cola** opcional.
  - Estelas que indican el sentido de giro y proyecciones sobre el eje real.
  - Valores numéricos en vivo de z₊, z₋ y x(t).
- **Osciloscopio de componentes:** Re e Im de **cada** exponencial. Las partes reales coinciden y se suman; las imaginarias son opuestas y se cancelan.
- **Resultado:** x(t) = Re{z₊ + z₋} junto a Im{z₊ + z₋} = 0, con los **puntos notables** marcados (máximos, mínimos y cruces por cero, en θ = kπ/2).
- **Espectro bilateral** de magnitud y fase, que se actualiza al mover A, f y φ.
- **Parámetros:**
  - Frecuencia f: 0,1 – 4 Hz.
  - Amplitud A: 0,1 – 1.
  - Fase φ: −180° a 180°.
  - Velocidad respecto al tiempo real: 0,1× a 2×.
- **Botones Coseno y Seno**, con la animación del operador −j / +j.
- **Modo continuo:** la señal se sigue dibujando en una ventana de 2 s que se desplaza. Sin él, la simulación se detiene a los 2 s.
- **Pausas en puntos notables** (desactivables), para comentar cada instante en clase.
- **Lectura con el cursor:** al pasar el mouse o el dedo sobre los gráficos se ven los valores exactos.
- **Tema claro y oscuro**, con un botón. La elección se recuerda.
- **Diseño adaptable:**
  - En computador, la app ocupa la ventana completa, sin desplazamiento.
  - En celular, el contenido se desplaza y la barra de controles queda fija abajo.
- **Una sola dependencia, y opcional:** MathJax, para mostrar las fórmulas. Si no carga (por ejemplo, sin internet), las fórmulas se muestran en HTML simple y todo lo demás funciona igual.

## Cómo usarlo

### En línea
Abre la [demo en GitHub Pages](https://manueldelahoz.github.io/euler-sintesis-de-sinusoides/).

### En local
```bash
git clone https://github.com/ManuelDeLaHoz/euler-sintesis-de-sinusoides.git
cd euler-sintesis-de-sinusoides
# Abre index.html con doble clic, o sirve la carpeta:
python -m http.server 8000   # y visita http://localhost:8000
```

### Publicar en GitHub Pages
1. En el repositorio, ve a **Settings → Pages**.
2. En *Build and deployment*, elige **Source: Deploy from a branch**, la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
3. Tras uno o dos minutos el sitio queda disponible en la URL de la demo.

## Controles

| Botón | Atajo | Qué hace |
|---|---|---|
| ∿ Coseno | `C` | Lleva la fase a φ = 0° (animación del operador +j) |
| ∿ Seno | `S` | Lleva la fase a φ = −90° (animación del operador −j) |
| ⏸ Pausar / ▶ Reproducir | `Espacio` | Pausa o reanuda; al terminar la ventana, vuelve a empezar |
| ↺ Reiniciar | `R` | Vuelve a t = 0 |
| ⟳ Continuo | `M` | Ventana deslizante en vez de detenerse a los 2 s |
| ➝ Cabeza-cola | `H` | Dibuja z₋ desde la punta de z₊ |
| ◉ Pausas | `P` | Pausa breve en cada punto notable (θ = kπ/2) |
| 🌙 Oscuro / ☀️ Claro | `T` | Cambia el tema |
| — | `+` / `−` | Sube o baja la velocidad |

Mover cualquier deslizador reinicia el trazado en t = 0.

## Guía sugerida para la clase

1. **Coseno.** Observa los fasores girando en sentidos opuestos y cómo sus partes imaginarias se cancelan en el osciloscopio de componentes.
2. **Seno.** El operador −j rota z₊ en −90° y z₋ en +90°. Resultado: la misma onda desplazada un cuarto de periodo.
3. **Fase y amplitud.** Mueve φ y A, y relaciona los coeficientes c±1 con el espectro bilateral (magnitud par, fase impar).
4. **Suma geométrica.** Activa *Cabeza-cola*: la punta de la suma siempre cae sobre el eje real, entre −A y A.
5. **Modo continuo.** Úsalo para mirar muchos periodos seguidos, por ejemplo al subir la frecuencia.

## Detalles de implementación

- HTML, CSS y JavaScript puros. Los cuatro gráficos se dibujan en `<canvas>` con resolución adaptada a pantallas HiDPI.
- Las curvas se calculan de forma **analítica** a partir de A, f y φ, así que no se acumula error y no se guarda historial.
- El tiempo avanza según el tiempo real transcurrido (`requestAnimationFrame` + Δt), por lo que la velocidad es la misma en un monitor de 60 Hz que en uno de 144 Hz.
- Los puntos notables se calculan exactamente: $t_k = \dfrac{k\pi/2 - \varphi}{2\pi f}$.

## Estructura del proyecto

```
├── index.html        # Simulador completo
├── docs/
│   └── captura.png   # Captura usada en este README
├── LICENSE
└── README.md
```

## Otros simuladores

- [Emisión estimulada interactiva](https://manueldelahoz.github.io/emision-estimulada-interactiva/): sistema láser de tres niveles con absorción, emisión espontánea y estimulada, inversión de población y umbral láser.
- [Fórmula de Euler interactiva](https://manueldelahoz.github.io/formula-de-euler-interactiva/): e^{jθ} en el círculo unitario, con sus partes real e imaginaria.
- [Índice de modulación AM](https://manueldelahoz.github.io/Indice-de-modulacion/): señal AM, detector de envolvente y espectro según el índice de modulación μ.

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE).
