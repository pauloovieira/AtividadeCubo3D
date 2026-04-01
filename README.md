# Cena 3D com Three.js

Aplicação que renderiza um cubo 3D interativo usando a biblioteca [Three.js](https://threejs.org/). O projeto demonstra os conceitos fundamentais de uma cena 3D: cena, câmera em perspectiva e renderizador, além de permitir a manipulação da câmera com o mouse.

---

## Como executar

O projeto é composto por um único arquivo `index.html` e não requer instalação de dependências.

1. Clone ou baixe o repositório:
   ```bash
   git clone https://github.com/seu-usuario/threejs-cubo-3d.git
   ```

2. Abra o arquivo `index.html` diretamente no navegador.


### Controles

| Ação | Controle |
|---|---|
| Rotacionar | Clique esquerdo + arrastar |
| Zoom | Scroll do mouse |
| Mover | Clique direito + arrastar |

---

## Câmera e perspectiva

A cena utiliza `THREE.PerspectiveCamera`, que simula a visão humana: objetos mais distantes aparecem menores, criando a sensação de profundidade.

```js
const camera = new THREE.PerspectiveCamera(
  60,   // FOV — campo de visão em graus
  window.innerWidth / window.innerHeight, // proporção da tela
  0.1,  // plano próximo — limite mínimo de renderização
  100   // plano distante — limite máximo de renderização
);
```

A câmera é posicionada em `(4, 3, 5)` e aponta para a origem `(0, 0, 0)`, oferecendo uma vista diagonal que evidencia a tridimensionalidade do cubo. O `OrbitControls` permite orbitar ao redor do objeto, fazendo zoom e movendo o ponto de observação livremente.
