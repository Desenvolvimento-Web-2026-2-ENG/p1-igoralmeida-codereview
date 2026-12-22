# Code Review — P1 Desenvolvimento Web

- **Aluno(a):** Igor Gonçalves de Almeida
- **Matrícula:** 202111250020
- **Versão do Projeto:** Versão A (Catálogo de Livros Técnicos)
- **Data da Entrega:** 21/12/2026

> **Instruções:** Documente abaixo cada problema encontrado no projeto-base. Inclua evidências reais (prints do DevTools, saídas de `curl`, erros no Console) salvas na pasta `evidencias/` e referenciadas aqui.

---

## Apontamento 1 — MIME type incorreto (`text/plain`) impede o carregamento do CSS
- **Arquivo e Linha:** `server.mjs` (linha 39)
- **Eixo Temático:** Servidor Web
- **Severidade:** Crítico
- **Diagnóstico e Impacto:** No objeto `MIME_TYPES`, a extensão `.css` está associada ao valor `'text/plain; charset=utf-8'` em vez de `'text/css; charset=utf-8'`. Como o documento `index.html` declara `<!DOCTYPE html>` (ativando o Modo Padrão / *Standards Mode*), os navegadores modernos rejeitam folhas de estilo servidas com MIME type incorreto por segurança e conformidade com a especificação. O impacto prático é que o arquivo `styles.css` é ignorado pelo navegador, gerando um aviso no Console e deixando toda a aplicação sem estilização.
- **Evidência:** `![Bloqueio do styles.css por MIME type incorreto no DevTools](./evidencias/evidencias01-mime-css.png)`
- **Correção Proposta:**
```javascript
const MIME_TYPES = {
  '.html': 'text/html; charset=utf-8',
  '.css': 'text/css; charset=utf-8',
  '.js': 'application/javascript; charset=utf-8',
  '.json': 'application/json; charset=utf-8'
};
```

---

## Apontamento 2 — Erro na leitura de arquivos estáticos retorna status HTTP `200 OK`
- **Arquivo e Linha:** `server.mjs` (linhas 49–53)
- **Eixo Temático:** Servidor Web
- **Severidade:** Crítico
- **Diagnóstico e Impacto:** Na função `servirArquivoEstatico`, caso ocorra qualquer erro em `fs.readFile`, o servidor responde com o código de status `200 OK` acompanhado do texto `'Arquivo não encontrado no servidor.'`. Isso viola o protocolo HTTP ao mascarar falhas reais como se fossem respostas bem-sucedidas, enganando navegadores, caches e ferramentas de monitoramento. Além disso, o tratamento não diferencia ausência do arquivo (`err.code === 'ENOENT'`, que deve retornar `404 Not Found`) de erros internos de permissão ou leitura em disco (que devem retornar `500 Internal Server Error`).
- **Evidência:** Análise estática em `server.mjs` (linhas 49–53), onde o bloco `if (err)` invoca explicitamente `res.writeHead(200, ...)` para qualquer falha de leitura de arquivo.
- **Correção Proposta:**
```javascript
fs.readFile(caminhoArquivo, (err, data) => {
  if (err) {
    const status = err.code === 'ENOENT' ? 404 : 500;
    const mensagem = status === 404
      ? 'Arquivo não encontrado no servidor.'
      : 'Erro interno ao ler o arquivo no servidor.';

    res.writeHead(status, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end(mensagem);
    return;
  }
  res.writeHead(200, { 'Content-Type': contentType });
  res.end(data);
});
```

---

## Apontamento 3 — Rota de API `/api/livros` retorna JSON com `Content-Type: text/html`
- **Arquivo e Linha:** `server.mjs` (linha 65)
- **Eixo Temático:** HTTP
- **Severidade:** Crítico
- **Diagnóstico e Impacto:** A rota `GET /api/livros` serializa os dados em JSON com `JSON.stringify(LIVROS_INICIAIS)`, mas envia o cabeçalho `Content-Type: text/html; charset=utf-8` em vez de `application/json; charset=utf-8`. Embora o `fetch()` com `.json()` ainda consiga converter o corpo no cliente, navegadores, proxies e clientes HTTP padronizados interpretam o conteúdo como documento HTML. Ao acessar `/api/livros` diretamente pelo navegador, o payload não é reconhecido como JSON e qualquer marcação HTML presente nos dados pode ser renderizada indevidamente.
- **Evidência:** `![Cabeçalho Content-Type incorreto na rota /api/livros via curl](./evidencias/evidencias02-header-api.png)`
- **Correção Proposta:**
```javascript
if (pathname === '/api/livros' && req.method === 'GET') {
  res.writeHead(200, { 'Content-Type': 'application/json; charset=utf-8' });
  res.end(JSON.stringify(LIVROS_INICIAIS));
  return;
}
```

---

## Apontamento 4 — Fallback retorna `200 OK` para rotas inexistentes e métodos HTTP não permitidos
- **Arquivo e Linha:** `server.mjs` (linhas 88–90)
- **Eixo Temático:** HTTP
- **Severidade:** Crítico
- **Diagnóstico e Impacto:** O fallback ao final do handler responde `200 OK` tanto para URLs inexistentes (ex.: `GET /rota-inexistente`) quanto para requisições com métodos não implementados em rotas válidas (ex.: `POST /api/livros` ou `DELETE /`). Isso quebra a semântica do protocolo HTTP: recursos inexistentes exigem `404 Not Found` e rotas válidas acessadas com métodos não aceitos exigem `405 Method Not Allowed` junto do cabeçalho `Allow`. Na prática, clientes baseados em `fetch()` interpretam `resposta.ok` como `true` mesmo diante de um erro.
- **Evidência:** `![Testes via curl retornando 200 OK para rota inexistente e método POST](./evidencias/evidencias03-curl-404-405.png)`
- **Correção Proposta:**
```javascript
const ROTAS_GET = new Set(['/', '/sobre', '/api/livros', '/styles.css', '/app.js']);

// Substituindo o fallback atual ao final do callback de http.createServer:
if (ROTAS_GET.has(pathname)) {
  res.writeHead(405, {
    'Content-Type': 'text/plain; charset=utf-8',
    'Allow': 'GET'
  });
  res.end('Erro: método HTTP não permitido para este recurso.');
  return;
}

res.writeHead(404, { 'Content-Type': 'text/plain; charset=utf-8' });
res.end('Erro: recurso não encontrado.');
```

---

## Apontamento 5 — Formulário inacessível: ausência de `<form>`, `<label>`, `<button>`, `type="email"` e validação nativa
- **Arquivo e Linha:** `index.html` (linhas 23–40)
- **Eixo Temático:** HTML
- **Severidade:** Crítico
- **Diagnóstico e Impacto:** A área de cadastro viola diversas boas práticas de HTML5 semântico e acessibilidade:
  1. Utiliza `<div id="form-livro">` em vez de `<form>`, impedindo o envio via tecla `Enter` e a validação nativa do navegador.
  2. Utiliza `<span>` em vez de `<label for="...">` (linhas 25, 30 e 35), removendo a associação programática entre o rótulo e o campo de entrada (prejudicando leitores de tela e impedindo o foco ao clicar no texto do rótulo).
  3. O campo de e-mail (`input-contato`, linha 36) usa `type="text"` em vez de `type="email"`, e nenhum campo possui o atributo `required`, desperdiçando a validação nativa de formato e obrigatoriedade.
  4. O acionador de envio (linha 39) é uma `<div class="btn-acao">` em vez de `<button type="submit">`, impossibilitando o foco e o acionamento via teclado (`Tab`, `Enter` e `Espaço`).
- **Evidência:** Inspeção do DOM em `index.html` (linhas 23–40) e teste de navegação via tecla `Tab`, no qual o foco pula completamente o elemento `#btn-adicionar`.
- **Correção Proposta:**
```html
<form id="form-livro">
  <div class="campo">
    <label for="input-titulo">Título do Livro:</label>
    <input type="text" id="input-titulo" name="titulo" placeholder="Ex.: Estruturas de Dados" required>
  </div>

  <div class="campo">
    <label for="input-autor">Autor:</label>
    <input type="text" id="input-autor" name="autor" placeholder="Ex.: Cormen" required>
  </div>

  <div class="campo">
    <label for="input-contato">E-mail de contato:</label>
    <input type="email" id="input-contato" name="contato" placeholder="aluno@instituicao.edu.br" required>
  </div>

  <button type="submit" class="btn-acao" id="btn-adicionar">Adicionar ao Catálogo</button>
</form>
```

---

## Apontamento 6 — Estouro de Box Model por uso de `width: 100%` sem `box-sizing: border-box`
- **Arquivo e Linha:** `styles.css` (linhas 34–40 e 77–83)
- **Eixo Temático:** CSS
- **Severidade:** Moderado
- **Diagnóstico e Impacto:** As classes `.painel-cadastro` (`width: 100%`, `padding: 28px`, `border: 6px`) e `.card-livro` (`width: 100%`, `padding: 24px`, `border: 4px`) operam no modo padrão `box-sizing: content-box`. Nesse modelo, o `padding` e a `border` são somados aos `100%` de largura do conteúdo, fazendo o painel ocupar `100% + 68px` e cada card ocupar `100% + 56px`. Quando o CSS é carregado, o painel ultrapassa o contêiner pai `#conteudo` e os cards transbordam suas colunas no grid, gerando sobreposição e desalinhamento visual.
- **Evidência:** Inspeção das regras `.painel-cadastro` (linhas 34–40) e `.card-livro` (linhas 77–83) em `styles.css`, sem redefinição global de `box-sizing`.
- **Correção Proposta:**
```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

---

## Apontamento 7 — Persistência no `localStorage` sem `JSON.stringify()` corrompe os dados salvos
- **Arquivo e Linha:** `app.js` (linha 58)
- **Eixo Temático:** JavaScript
- **Severidade:** Crítico
- **Diagnóstico e Impacto:** Ao salvar o array `livros` com `localStorage.setItem(STORAGE_KEY, livros)`, a API do `localStorage` converte o valor implicitamente para string usando `.toString()`, gravando literalmente `"[object Object],[object Object],..."`. Quando o usuário recarrega a página (`F5`), a função `carregarLivros` tenta executar `JSON.parse(salvos)` (linha 15), dispara um `SyntaxError`, registra o aviso `Falha ao ler cache local:` no Console e recarrega apenas os dados iniciais da API, perdendo permanentemente todos os livros cadastrados pelo usuário.
- **Evidência:** `![Valor corrompido no Local Storage e SyntaxError no Console após F5](./evidencias/evidencias04-localstorage-erro.png)`
- **Correção Proposta:**
```javascript
// Persistência local dos livros
localStorage.setItem(STORAGE_KEY, JSON.stringify(livros));
```

---

## Apontamento 8 — Ausência de validação de entradas e acoplamento ao evento `click`
- **Arquivo e Linha:** `app.js` (linhas 47–64)
- **Eixo Temático:** JavaScript
- **Severidade:** Moderado
- **Diagnóstico e Impacto:** O fluxo de cadastro escuta apenas o evento `click` no elemento `#btn-adicionar` em vez do evento `submit` do formulário, ignorando a validação nativa HTML5 e o envio pela tecla `Enter`. Além disso, não há sanitização com `.trim()` nem validação de preenchimento dos campos. Como resultado, clicar no botão com os campos vazios (ou apenas com espaços) insere objetos sem dados no array `livros`, renderiza cards em branco na tela e persiste registros inválidos.
- **Evidência:** Teste manual na interface clicando em "Adicionar ao Catálogo" com todos os campos em branco, resultando na criação de um card vazio na lista de livros.
- **Correção Proposta:**
```javascript
const formLivro = document.getElementById('form-livro');

formLivro.addEventListener('submit', (event) => {
  event.preventDefault();

  const titulo = inputTitulo.value.trim();
  const autor = inputAutor.value.trim();
  const contato = inputContato.value.trim();

  if (!titulo || !autor || !contato) {
    alert('Preencha todos os campos obrigatórios antes de adicionar o livro.');
    return;
  }

  const novoLivro = {
    id: Date.now(),
    titulo,
    autor,
    contato
  };

  livros.push(novoLivro);
  localStorage.setItem(STORAGE_KEY, JSON.stringify(livros));

  renderizarLivros();
  formLivro.reset();
});
```

---

## Apontamento 9 — Falta de verificação de `resposta.ok` na requisição `fetch`
- **Arquivo e Linha:** `app.js` (linhas 24–25)
- **Eixo Temático:** JavaScript
- **Severidade:** Moderado
- **Diagnóstico e Impacto:** Na função `carregarLivros`, o código chama `await resposta.json()` imediatamente após `await fetch('/api/livros')`, sem verificar se `resposta.ok` é `true`. Como a `Fetch API` só rejeita a *Promise* em falhas de rede (e não em códigos de erro HTTP como `404` ou `500`), qualquer resposta de erro retornada pelo servidor em texto plano ou HTML faz `resposta.json()` falhar com um `SyntaxError` genérico no Console, mascarando o real código de status HTTP da falha.
- **Evidência:** Inspeção do bloco `try/catch` em `app.js` (linhas 23–29), onde não há checagem de `resposta.ok` nem tratamento de status HTTP de erro.
- **Correção Proposta:**
```javascript
try {
  const resposta = await fetch('/api/livros');
  if (!resposta.ok) {
    throw new Error(`Erro HTTP ao buscar livros: status ${resposta.status}`);
  }
  const dados = await resposta.json();
  if (!Array.isArray(dados)) {
    throw new Error('Formato de dados inválido recebido da API.');
  }
  livros = dados;
  renderizarLivros();
} catch (erro) {
  console.error('Erro ao buscar livros da API:', erro);
}
```
