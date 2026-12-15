# Minhas tarefas

Quadro kanban de tarefas com **pet ajudante**, **regras fixas** e **temas personalizáveis**, feito para organizar o dia a dia de trabalho e a vida pessoal em um só lugar. Funciona no celular e no computador.

![Quadro de tarefas no computador](docs/quadro.png)

## Por que fiz

Eu anotava as tarefas em uma folha e as regras do trabalho em outra. Queria uma única tela, rápida de usar e com a minha cara, para anotar, mover e concluir tarefas sem perder as regras que não podem ser esquecidas.

## O que ele faz

- **Duas áreas** (Trabalho e Pessoal), cada uma com seu quadro kanban: *A fazer → Fazendo → Feito hoje*.
- **Arrastar e soltar** os cartões entre colunas (mouse e toque) e reordenar dentro da coluna.
- **Detalhes da tarefa:** prioridade, prazo com aviso de atraso, horário com lembrete, repetição diária ou semanal, passos com caixinhas de seleção e observação em formato de post-it colorido.
- **Pet ajudante** (4 opções ou nenhum): conversa por texto para anotar tarefas e regras. O assistente é restrito ao assunto do app e recusa o que for de fora.
- **Regras fixas:** uma "gaveta" arrastável, com busca, onde dá para escrever um textão e pedir para o app organizar em regras curtas e corrigidas.
- **Processos:** atalhos que montam pedidos prontos para tarefas repetitivas do trabalho.
- **Temas** (5 opções) e pets escolhidos em um painel de pré-visualização.
- **Ditado por voz** nos navegadores que suportam.
- **Privacidade:** tela de bloqueio com PIN, que tranca sozinha após alguns minutos sem uso.
- **Segurança de uso:** confirmação antes de apagar e aviso com "Desfazer".

| Celular | Temas e pets | Regras fixas |
|---|---|---|
| ![Celular](docs/celular.png) | ![Temas e pets](docs/temas-e-pets.png) | ![Regras fixas](docs/regras.png) |

## Como foi construído

- **HTML, CSS e JavaScript puros**, em um único arquivo (`index.html`), sem framework e sem etapa de build.
- **Persistência** no banco de dados do próprio artefato (tarefas, regras e configurações), com atualização em tempo real.
- **IA** (modelo da Anthropic) para interpretar os pedidos do chat e organizar as regras. As respostas voltam em JSON validado antes de salvar qualquer coisa.
- **Arrastar e soltar** implementado com Pointer Events, sem biblioteca, e com alça própria para não atrapalhar a rolagem no celular.
- **PIN** guardado como hash SHA-256 com sal (Web Crypto), com limite de tentativas.
- **Acessibilidade e responsividade:** rótulos nos botões de ícone, foco por teclado nas janelas e layout que vira gaveta/painel conforme a tela.
- Verificado com testes automatizados (**Playwright**) durante o desenvolvimento, em desktop e celular (arrastar, apagar com confirmação, bloqueio, temas e chat).

## Como usar

O app foi feito para rodar como artefato do Claude, que fornece o banco de dados e a IA. Abrindo o `index.html` direto no navegador, a interface carrega, mas sem salvar dados nem usar o pet.

## Próximos passos

- Versão compartilhada para duas pessoas, com "de quem é" cada tarefa.
- Visão semanal do que foi concluído.

---

Feito por **Amanda**.
