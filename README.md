# Buquê 3D — Flores que Nunca Murcham

Projeto WebGL/Three.js com flores modeladas proceduralmente, embalagem cônica, laço e nove borboletas 3D multicoloridas com trajetórias orbitais e batimento independente das asas.

## Arquivos
- `index.html`: página e interface.
- `style.css`: composição, HUD e responsividade.
- `src/main.js`: cena Three.js, iluminação, câmera e cronograma.
- `src/bouquet.js`: modelagem procedural das rosas, lírios, folhas e embalagem.
- `src/butterfly.js`: nove borboletas de cores variadas, com asas articuladas, antenas e voos orbitais em diferentes profundidades e alturas.
- `src/particles.js`: partículas ambientais discretas.

## Como executar
O projeto usa módulos ES e importa Three.js por CDN. Abra a pasta em um servidor local (não abra o HTML por `file://`).

Com VS Code:
1. Instale a extensão **Live Server**.
2. Abra a pasta `buque_3d_projeto`.
3. Clique com o botão direito em `index.html` e escolha **Open with Live Server**.

Ou com Python instalado:
```bash
python -m http.server 8000
```
Depois acesse `http://localhost:8000`.

## Controles
- O botão **REINICIAR** reinicia a sequência de construção.
- A tela de carregamento desaparece após o primeiro quadro 3D ser renderizado.
- Redimensionamento automático para desktop e celular.

## Observação de fidelidade
O vídeo de referência tem 15 segundos e mostra a sequência: borboleta isolada no fundo preto; embalagem e laço surgindo; flores sendo montadas; buquê completo; aproximações macro das flores; retorno ao enquadramento geral. O projeto reproduz essa progressão com geometria 3D criada em código, sem imagens 2D externas. A forma exata de cada pétala é procedural, portanto não é uma captura ou cópia pixel a pixel do vídeo.
