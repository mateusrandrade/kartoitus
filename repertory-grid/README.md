# Avaliação 4 – Como pensar historicamente a América?

Repertory Grid — História da América Colonial (2026-3) · revisão 1.1

Aplicação estática para a Avaliação 4. Quatro rodadas, três perguntas por rodada, síntese e exportação em TXT. Sem dependências externas, banco de dados, login ou analytics próprios.

## Publicação no Kartoitus

Copie a pasta `repertory-grid/` inteira para a raiz dos arquivos publicados do site, mantendo a estrutura de diretórios. Se o site usa um gerador estático, coloque-a no diretório de arquivos estáticos que é copiado sem transformação para a raiz da publicação (por exemplo, `static/` em Hugo ou `public/` em outros geradores; confira a configuração efetiva). Não substitua o `index.html` da página inicial do blog. Após o deploy, confira `https://kartoitus.com.br/repertory-grid/`.

Para testar localmente, abra `index.html` com os arquivos ao lado ou execute na pasta `repertory-grid`:

```sh
python -m http.server 8000
```

Abra `http://localhost:8000/` no navegador. O comportamento de localStorage em URLs file:// depende do navegador; prefira HTTP(S) para a atividade.

## Estrutura

- `index.html`: estrutura e textos da apresentação.
- `style.css`: visual, responsividade.
- `activity.js`: cartões, títulos, descrições, ideias-chave, perguntas, semestre, composição dos trios.
- `app.js`: navegação, salvamento local, validação de preenchimento, exportação.
- `assets/cards/`: 11 frentes originais convertidas para WebP e 11 imagens JPG com os créditos originais preservados.

Para reduzir para três rodadas, remova uma entrada da lista `rounds` em `activity.js` **antes de publicar e de iniciar a atividade**; a navegação e o TXT se ajustam automaticamente. Se a atividade já foi usada, altere também `id` para separar os rascunhos anteriores. Para um novo semestre, altere `semester` e `id` e ajuste os textos/títulos conforme necessário. Os títulos analíticos das rodadas e possíveis constructos não são mostrados aos estudantes.

## Dados e entrega

Nome, matrícula, escolhas, eixos e argumentos são gravados no localStorage do navegador, associados ao domínio e à versão da atividade. O salvamento não sincroniza dispositivos, pode ser bloqueado em alguns contextos e não protege contra limpeza do navegador. Não compartilhe um navegador/dispositivo sem apagar o rascunho após a entrega. O site não envia respostas automaticamente; o estudante baixa o TXT UTF-8 e anexa no Classroom. A opção de copiar o texto é uma alternativa, e o aluno pode baixar um rascunho incompleto. O TXT inclui a composição de cada trio, o ID da rodada, os campos padronizados e o estado COMPLETO/RASCUNHO. O estado COMPLETO indica apenas que os campos foram preenchidos, não correção acadêmica.

## Conferência pré-aula

1. Abrir o endereço publicado em janela normal.
2. Preencher nome, matrícula e uma rodada; recarregar e confirmar a persistência.
3. Conferir as imagens, a ampliação e as descrições/creditos em cada rodada.
4. Preencher as quatro rodadas e a síntese; baixar e abrir o TXT, conferir acentos e nome de arquivo.
5. Repetir em Android e iOS, inclusive anexando o TXT a uma atividade de teste no Classroom.
6. Apagar o rascunho de teste e confirmar a versão final. Evitar alterar trios durante a avaliação.

A descrição textual de cada cartão foi transcrita das faces pares (Slide2–Slide22) do arquivo de impressão fornecido. Os títulos das frentes são mantidos; quando a face de texto tem um título diferente, ele é explicitado. As imagens e créditos são mantidos conforme os materiais fornecidos; antes de publicar, revisar as licenças e condições de reutilização de cada imagem, especialmente as que não são de domínio público. As perguntas dos versos são consultáveis, mas não são campos adicionais de resposta.

## Revisão 1.1

Título oficial do plano de curso, maior destaque às instruções das perguntas 2 e 3 e da síntese. A configuração `guidance` em `activity.js` contém as orientações. O campo `version` identifica a revisão exportada; `id` permanece igual à v1 para preservar rascunhos no mesmo endereço e navegador. O TXT mantém a estrutura das respostas e acrescenta o título oficial no cabeçalho.
