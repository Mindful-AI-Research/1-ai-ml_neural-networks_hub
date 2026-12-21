# How Neural Networks Learn: From Brain Cells to Artificial Neurons

> **The central idea:** signals are received, weighted, combined, and transformed into an output. During training, a neural network updates its weights so that its predictions become more accurate.

Artificial intelligence draws inspiration from the way biological neurons process information. Although a computer model is not a living brain cell, both systems can be described through a useful shared idea: receiving signals, combining information, and producing an output.

## 1. How a biological neuron works

A biological neuron receives information through structures called **dendrites**. These branches collect signals from other neurons and carry them toward the cell body, where incoming activity is integrated.

When the combined input is strong enough to reach a threshold, the neuron generates a brief electrical event known as an **action potential**, or *spike*.

In a simplified description, the neuron's voltage rises beyond a threshold of approximately **−55 mV** and then returns toward its resting level, around **−70 mV**. The electrical impulse travels along the **axon**, which carries the signal away from the cell body. A **myelin sheath** surrounding parts of the axon helps the impulse travel more quickly. At the axon terminals, the signal is passed on to other cells.

## 2. How an artificial neuron processes information

An artificial neuron follows a comparable computational pattern.

It receives a set of input values. Each input is multiplied by a **weight**, representing how strongly that input contributes to the calculation. Positive weights increase the combined value; negative weights reduce it.

The neuron adds these weighted inputs together and includes a **bias**, which shifts the value at which activation occurs. The result is then passed through an **activation function**, which determines the neuron's output.

In simplified mathematical form:

\[
z = \sum_{i=1}^{n} w_i x_i + b
\]

\[
y = f(z)
\]

Here, \(x_i\) represents an input, \(w_i\) its weight, \(b\) the bias, and \(f\) the activation function.

### Biological and artificial neurons compared

| Biological system | Artificial neural network |
|---|---|
| Dendrites collect incoming signals | Input values are received |
| Synaptic connections vary in strength | Weights determine each input's influence |
| The cell body integrates incoming activity | Weighted inputs are summed and combined with a bias |
| A threshold helps trigger an action potential | An activation function transforms the summed value |
| The axon carries the impulse onward | The output is passed to another neuron or layer |

## 3. Learning through connections and scale

The human brain contains on the order of **100 billion neurons**, interacting through an immense network of connections.

Artificial neural networks use many computational units to perform mathematical operations repeatedly. Modern systems can execute large numbers of these operations on graphics processing units (**GPUs**).

Learning takes place when the network's weights are adjusted during training. The model compares its outputs with the desired results and updates its parameters so that its performance improves. This process is often compared with the way biological connections can become stronger or weaker, although the mechanisms in brains and machine-learning systems are not the same.

The more useful the adjustments, the better the network becomes at mapping inputs to the outputs it is being trained to produce.

> **A remarkable idea:** one of today's most powerful technologies takes inspiration from one of nature's oldest information-processing systems: the human brain.

## Animated illustration: A signal moving through an artificial neuron

The illustration below is an animated, simplified representation. Input signals travel toward a neuron, are combined, and produce an output signal.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 300" role="img" aria-labelledby="neuron-title neuron-desc">
  <title id="neuron-title">Animated artificial neuron</title>
  <desc id="neuron-desc">Three input signals move toward a central neuron. The neuron processes them and sends an output signal to the right.</desc>
  <defs>
    <linearGradient id="neuronGlow" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#38bdf8"/>
      <stop offset="100%" stop-color="#2dd4bf"/>
    </linearGradient>
    <filter id="softGlow" x="-80%" y="-80%" width="260%" height="260%">
      <feGaussianBlur stdDeviation="5" result="blur"/>
      <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <rect x="1" y="1" width="718" height="298" rx="18" fill="#0b1220" stroke="#26364b"/>
  <g font-family="Arial, sans-serif" fill="#dbeafe" font-size="14">
    <text x="38" y="38" font-weight="700">INPUTS</text>
    <text x="286" y="38" font-weight="700">PROCESSING</text>
    <text x="590" y="38" font-weight="700">OUTPUT</text>
    <text x="38" y="268" fill="#94a3b8" font-size="12">Signals</text>
    <text x="300" y="268" fill="#94a3b8" font-size="12">Weighted sum + bias</text>
    <text x="592" y="268" fill="#94a3b8" font-size="12">Prediction signal</text>
  </g>

  <g fill="none" stroke="#41617e" stroke-width="3" stroke-linecap="round">
    <path d="M85 92 C170 92 190 118 286 145"/>
    <path d="M85 150 C170 150 205 150 286 150"/>
    <path d="M85 208 C170 208 190 182 286 155"/>
    <path d="M414 150 C500 150 520 150 620 150"/>
  </g>

  <g fill="#38bdf8">
    <circle cx="85" cy="92" r="7"/><circle cx="85" cy="150" r="7"/><circle cx="85" cy="208" r="7"/>
  </g>

  <g fill="#2dd4bf" filter="url(#softGlow)">
    <circle r="5">
      <animateMotion dur="2.2s" repeatCount="indefinite" path="M85 92 C170 92 190 118 286 145"/>
    </circle>
    <circle r="5">
      <animateMotion dur="1.8s" begin="-0.6s" repeatCount="indefinite" path="M85 150 C170 150 205 150 286 150"/>
    </circle>
    <circle r="5">
      <animateMotion dur="2.5s" begin="-1.1s" repeatCount="indefinite" path="M85 208 C170 208 190 182 286 155"/>
    </circle>
    <circle r="6">
      <animateMotion dur="1.7s" begin="-0.4s" repeatCount="indefinite" path="M414 150 C500 150 520 150 620 150"/>
    </circle>
  </g>

  <g>
    <circle cx="350" cy="150" r="64" fill="#10283b" stroke="url(#neuronGlow)" stroke-width="4" filter="url(#softGlow)">
      <animate attributeName="r" values="61;66;61" dur="2.4s" repeatCount="indefinite"/>
    </circle>
    <circle cx="350" cy="150" r="42" fill="#123b50" opacity=".8"/>
    <g fill="#e0f2fe" font-family="Arial, sans-serif" text-anchor="middle">
      <text x="350" y="145" font-size="16" font-weight="700">Σ</text>
      <text x="350" y="166" font-size="11">+ bias</text>
    </g>
  </g>

  <g stroke="#2dd4bf" stroke-width="2" fill="none" stroke-linecap="round">
    <path d="M620 150 l-12 -8 m12 8 l-12 8"/>
  </g>
  <g font-family="Arial, sans-serif" font-size="12" fill="#7dd3fc">
    <text x="111" y="78">x₁ · w₁</text>
    <text x="111" y="139">x₂ · w₂</text>
    <text x="111" y="229">x₃ · w₃</text>
    <text x="466" y="135">activation</text>
  </g>
</svg>

---

`#ArtificialIntelligence` `#Neuroscience` `#MachineLearning` `#NeuralNetworks` `#Technology`
