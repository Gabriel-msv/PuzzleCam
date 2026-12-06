# PuzzleCam

**Transforme suas fotografias em quebra-cabeças usando apenas as mãos!**

PuzzleCam é uma aplicação web interativa que utiliza a webcam e reconhecimento de gestos para transformar fotografias em quebra-cabeças digitais. O usuário pode capturar imagens, movimentar peças com as mãos e acompanhar a montagem em tempo real, sem precisar utilizar mouse ou teclado para jogar.

## Funcionalidades

- **Reconhecimento de mãos:** utiliza a webcam para identificar e acompanhar as mãos do usuário.
- **Captura por gestos:** permite tirar fotografias utilizando gestos com as mãos.
- **Efeitos visuais:** aplica filtros e ajustes nas imagens capturadas.
- **Quebra-cabeças interativos:** divide as fotografias em nove peças (3×3).
- **Movimentação por gestos:** permite arrastar e encaixar as peças utilizando as mãos.
- **Animações:** apresenta uma animação especial após a conclusão do quebra-cabeça.
- **Galeria:** armazena as fotografias concluídas durante a sessão.
- **Exportação:** permite gerar e baixar uma faixa de fotografias em formato PNG.

## Como funciona

1. O usuário acessa a aplicação e permite o uso da webcam.
2. O MediaPipe inicializa o reconhecimento das mãos.
3. O sistema identifica os gestos realizados pelo usuário.
4. Ao realizar o gesto de captura com as duas mãos, uma contagem regressiva é iniciada.
5. A fotografia é capturada e processada com efeitos visuais.
6. A imagem é dividida em nove peças.
7. O usuário movimenta as peças utilizando gestos.
8. Ao completar o quebra-cabeça, a imagem é adicionada à galeria.
9. O usuário pode repetir o processo e exportar suas fotografias.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização e interface |
| JavaScript | Lógica e interatividade |
| MediaPipe Tasks Vision | Reconhecimento e rastreamento das mãos |
| Canvas API | Captura, processamento e renderização das imagens |
| WebRTC | Acesso à webcam através do navegador |
| WebAssembly | Suporte à execução do MediaPipe |

## Estrutura do projeto

```text
PuzzleCam/
│
├── index.html
│
├── app.js
│
├── css/
│   └── styles.css
│
└── README.md
```

- `index.html`: estrutura principal da aplicação.
- `app.js`: lógica de funcionamento, reconhecimento de gestos, captura e quebra-cabeças.
- `css/styles.css`: estilos e organização visual da interface.
- `README.md`: documentação do projeto.

## Como executar

O projeto não exige instalação de frameworks ou dependências através de um gerenciador de pacotes.

1. Clone o repositório:

```bash
git clone https://github.com/Gabriel-msv/PuzzleCam.git
```

2. Entre na pasta:

```bash
cd PuzzleCam
```

3. Inicie um servidor local. Por exemplo, utilizando Python:

```bash
python3 -m http.server 8000
```

4. Abra o navegador e acesse:

```text
http://localhost:8000
```

5. Permita o acesso à webcam quando solicitado.

> **Importante:** o acesso à câmera exige um contexto seguro. Utilize `localhost` durante o desenvolvimento ou hospede a aplicação em um servidor com HTTPS.

## Arquitetura

O PuzzleCam funciona inteiramente no navegador, utilizando JavaScript para coordenar os diferentes componentes.

O MediaPipe realiza o reconhecimento das mãos, enquanto o Canvas API é responsável pelo processamento e pela manipulação das imagens. A interação entre esses componentes permite que os gestos sejam convertidos em ações dentro do quebra-cabeça.

A aplicação não depende de um servidor de backend ou banco de dados para suas funcionalidades principais. As fotografias da galeria são mantidas durante a sessão no navegador.

## Autor

Desenvolvido por **Gabriel M. S.**

---

*PuzzleCam — Uma nova maneira de interagir com fotografias.*
