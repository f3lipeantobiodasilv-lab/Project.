# Readme.md — Spider-Man 1PP (React Three Fiber + Three.js)

Este documento define a arquitetura, as convenções e as diretrizes técnicas para desenvolver e manter este projeto. Ele deve ser atualizado sempre que novas camadas de gameplay, shaders ou pipelines de assets forem adicionadas.

## Visão Geral do Escopo Atual
- **Perspectiva:** Primeira pessoa (1PP) com referência corporal/esqueleto do Homem-Aranha carregado do GitHub.
- **Mecânica principal atual:** Web swing com inércia real, teias saindo dos web shooters nos pulsos e animação procedural de ossos e resposta de pele/malha.
- **Cenário base:** Baseplate PBR com obstáculos geométricos para testes de ancoragem, trajetória e inércia.

---

## Architecture & Fundamentals
- **Unidades físicas:** 1 unidade Three.js = 1 metro. Mantenha escala real no modelo, na baseplate e nos obstáculos para que gravidade, velocidade e alcance da teia tenham sensação consistente.
- **Separação de responsabilidades:**
  - `src/scene/` — Câmera 1PP, baseplate, obstáculos e iluminação.
  - `src/character/` — Carregamento do GLTF/GLB do GitHub, mapeamento de ossos/web shooters, solvers de IK e deformação procedural.
  - `src/physics/` — Estado de posição, velocidade, inércia, restrição de teia e raycasting de ancoragem.
  - `src/shaders/` — Shaders customizados e extensões de materiais.
- **Não mutar estado React no loop:** Nunca chame `setState` dentro de `useFrame`. Atualize `Vector3`, `Quaternion`, `Matrix4`, `BufferAttribute` e refs diretamente.
- **Delta time seguro:** Clamp `delta` (ex.: `Math.min(delta, 0.05)`) no `useFrame` para evitar saltos físicos ou de mola/IK ao trocar de aba ou ter queda momentânea de FPS.

---

## React Three Fiber (R3F) & Interaction
- Use `useFrame((state, delta) => ...)` para física, orientação de ossos, atualização da geometria da teia e sincronização da câmera.
- Reutilize objetos temporários (`const _vec = new THREE.Vector3()`, `_quat = new THREE.Quaternion()`) fora do `useFrame` para evitar pressão de Garbage Collector.
- **Interação e Pointer Lock:** Gerencie captura de ponteiro, disparo/soltura de teia e inputs de forma limpa com limpeza de event listeners no `useEffect`.
- **Raycast de teia:** Dispare raios a partir da câmera/mira para encontrar pontos válidos nos obstáculos/estruturas, mas calcule o render visual da teia a partir da posição mundial real do osso/nó do web shooter até o ponto de ancoragem.

---

## Animation (Procedural, IK & Skin/Cloth)
- **Cinemática Inversa (IK) e orientação de ossos:** Calcule rotações de ombro, cotovelo e pulso (two-bone IK / look-at com pole vector) para apontar a mão/web shooter ao ponto de ancoragem e ajustar postura durante o balanço.
- **Inércia no modelo:** Combine o vetor de velocidade/inércia do corpo com a direção do olhar para inclinar torso, pernas e braços de forma orgânica sem desconectar a visão 1PP.
- **Pele, roupa e partes secundárias:** Implemente sistemas massa-mola (`spring-damper`) ou deslocamento baseado em aceleração/velocidade para simular tensão muscular/tecido e partes soltas com amortecimento estável (sem oscilações infinitas).
- Atualize `skeleton.update()` ou matrizes de ossos na ordem correta após modificar `quaternion` / `rotation` dos ossos.

---

## Geometry & Asset Pipeline
- **Modelo do GitHub:** Padronize o export em `.glb` (ou `.gltf` com caminhos acessíveis), nomes de ossos claros e eixos alinhados (`+Y` up, escala aplicada).
- **Baseplate e obstáculos:** Construa o baseplate e obstáculos modulares (pilares, blocos, vigas, rampas) com dimensões claras e normais consistentes (`computeVertexNormals()` quando gerar/modificar geometria procedural).
- **Limpeza de memória:** Ao desmontar componentes ou trocar assets, faça `dispose()` de geometrias, materiais e texturas criadas manualmente.

---

## Loaders & Textures
- Use `GLTFLoader` / `useGLTF` para o modelo do Homem-Aranha e `TextureLoader` (ou `useTexture`) para mapas PBR.
- **Color space correto:**
  - Mapas de cor (`map` / albedo / emissive) devem usar `THREE.SRGBColorSpace`.
  - Mapas de dados (`normalMap`, `roughnessMap`, `metalnessMap`, `aoMap`) devem usar `THREE.NoColorSpace` (linear).
- Configure `wrapS = THREE.RepeatWrapping`, `wrapT = THREE.RepeatWrapping` e `anisotropy` no baseplate e obstáculos para evitar borrões em ângulos rasantes.

---

## Materials & Lighting
- **Materiais PBR:** Utilize `MeshStandardMaterial` (ou `MeshPhysicalMaterial` quando precisar de clearcoat/sheen específico) com `roughness`, `metalness`, `normalMap`, `roughnessMap` e `aoMap` calibrados para não parecerem plástico excessivo ou superfícies lavadas. Lembre-se de que `roughness` escalar multiplica o `roughnessMap`.
- **Iluminação:** Combine luz ambiente/hemisférica suave + luz direcional principal com sombras configuradas (bounding box da sombra cobrindo a área ativa do baseplate e obstáculos sem estourar resolução). Evite dezenas de luzes com sombra em tempo real.

---

## Shaders & Post-Processing
- **Shaders:** Prefira estender materiais existentes (`onBeforeCompile` ou `ShaderMaterial`) quando quiser efeitos como tensão/estiramento dinâmico na teia, reflexos molhados/desgaste no baseplate ou resposta visual de velocidade.
- **Post-Processing:** Mantenha efeitos de pós-processamento leves e opcionais (ex.: tone mapping ACES Filmic, bloom sutil em destaques, antialiasing compatível com o renderer) para preservar fluidez e nitidez na visão em primeira pessoa.

---

## Performance
- Alvo de **60 FPS estáveis** com alocação zero por frame dentro de `useFrame`.
- Reutilize materiais e geometrias entre obstáculos repetidos (`InstancedMesh` quando houver muitos elementos idênticos).
- Ajuste resolução de sombras, tamanho de texturas PBR e densidade de cálculo procedural conforme a capacidade da GPU do dispositivo.
- Meça gargalos reais (draw calls, tempo de CPU em `useFrame` e tempo de GPU) antes de otimizar às cegas.
