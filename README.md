# README.md

O campo de pesquisa do header envia uma requisição para `api/busca_global.php`, que consulta as quatro entidades e retorna os resultados agrupados, cada um com um link direto para o respectivo registro.

```php
$t = "%{$termo}%";
$out = [
  'produtos' => q('SELECT CODIGO_DO_PRODUTO id, NOME_DO_PRODUTO txt FROM tabela_de_produtos
                    WHERE NOME_DO_PRODUTO LIKE ? OR CODIGO_DO_PRODUTO LIKE ? LIMIT 5', [$t,$t]),
  'clientes' => q('SELECT CPF id, NOME txt FROM tabela_de_clientes
                    WHERE NOME LIKE ? OR CPF LIKE ? LIMIT 5', [$t,$t]),
  'vendedores'=> q('SELECT MATRICULA id, NOME txt FROM tabela_de_vendedores
                    WHERE NOME LIKE ? OR MATRICULA LIKE ? LIMIT 5', [$t,$t]),
  'notas'     => q('SELECT NUMERO id, NUMERO txt FROM notas_fiscais WHERE NUMERO LIKE ? LIMIT 5', [$t]),
];
header('Content-Type: application/json'); echo json_encode($out, JSON_UNESCAPED_UNICODE);
```

No JavaScript, a pesquisa utiliza **debounce de 300 ms**, exige pelo menos 2 caracteres, permite navegação pelo teclado usando as setas e Enter e mostra o estado:

> "Nenhum resultado para …"

---

# 15. Frontend: CSS, JavaScript, tabelas, modais e máscaras

## 15.1 `assets/css/app.css` — sistema de design

```css
:root {
  /* Marca Sucos Vendas */
  --verde-800:#12603a; --verde-600:#1f8a4c; --verde-100:#e6f4ec;
  --laranja-500:#f47b20; --amarelo-400:#ffc21a;

  /* Neutros */
  --cinza-900:#12211a; --cinza-600:#5b6b63; --cinza-200:#e4e9e6; --branco:#fff;

  /* Semânticos */
  --sucesso:#1f8a4c; --erro:#d64545; --alerta:#e8a33d; --info:#2f6fed;

  /* Base */
  --radius:10px;
  --sombra:0 1px 2px rgb(18 33 26 / .08);
  --espaco:8px;
  --fonte:"Inter", "Segoe UI", system-ui, sans-serif;
}
```

Regra do projeto:

**Nenhuma cor deve ser inserida diretamente nos componentes.**

Todos os componentes devem utilizar as variáveis acima.

Utilizar uma sombra discreta, sem gradientes decorativos, mantendo a densidade e organização de um software comercial.

Componentes definidos:

* `.card`
* `.kpi`
* `.btn`
* `.btn--primario`
* `.btn--secundario`
* `.btn--perigo`
* `.btn--ghost`
* `.badge`
* `.tabela`
* `.paginacao`
* `.modal`
* `.toast`
* `.form-campo`
* `.produto-card`
* `.sidebar`
* `.topbar`
* `.estado-vazio`
* `.skeleton`

---

## 15.2 `assets/js/app.js`

```js
// Máscaras de entrada
const mascaras = {
  cpf:  v => v.replace(/\D/g,'').slice(0,11)
              .replace(/(\d{3})(\d)/,'$1.$2').replace(/(\d{3})(\d)/,'$1.$2')
              .replace(/(\d{3})(\d{1,2})$/,'$1-$2'),

  cep:  v => v.replace(/\D/g,'').slice(0,8)
              .replace(/(\d{5})(\d)/,'$1-$2'),

  moeda:v => (Number(v.replace(/\D/g,''))/100)
              .toLocaleString('pt-BR',{minimumFractionDigits:2}),
};

document.querySelectorAll('[data-mask]').forEach(el =>
  el.addEventListener('input', () => {
    el.value = mascaras[el.dataset.mask](el.value);
  })
);

// Confirmação antes de excluir
document.querySelectorAll('form[data-confirm]').forEach(f =>
  f.addEventListener('submit', e => {
    e.preventDefault();
    abrirModalConfirmacao(f.dataset.confirm, () => f.submit());
  })
);
```

Também implementar:

* ordenação por clique no cabeçalho;
* alteração dos parâmetros `?ord=&dir=`;
* pesquisa com debounce;
* alternância da sidebar;
* persistência da sidebar utilizando `localStorage`;
* notificações Toast com fechamento automático após 4 segundos;
* modais acessíveis;
* foco preso dentro do modal;
* fechamento com `Esc`;
* atributo `aria-modal="true"`;
* skeletons de carregamento.

---

# 15.3 Tabelas profissionais

Cada tabela administrativa deve possuir:

* **cabeçalho fixo** usando `position: sticky; top: 0`;
* ordenação por coluna;
* pesquisa;
* filtros;
* paginação;
* contagem de registros;
* coluna de ações;
* confirmação antes da exclusão;
* notificações de sucesso;
* notificações de erro;
* estado vazio ilustrado;
* skeleton durante o carregamento.

Exemplo de contador:

> Mostrando 1–15 de 320

---

# 16. Identidade visual — Sucos Vendas

Toda a interface deve ser baseada na identidade visual da logo da marca.

### Cores

Utilizar o verde da marca como cor principal:

* sidebar;
* cabeçalhos;
* botões principais.

Utilizar laranja e amarelo como cores de destaque:

* preços;
* promoções;
* badges;
* informações importantes.

Utilizar tons neutros frios no fundo.

### Tipografia

Utilizar uma família de fonte sem serifa e geométrica.

Títulos:

* peso 700;
* leve redução no espaçamento entre letras.

Números:

* utilizar `font-variant-numeric: tabular-nums`;
* manter valores perfeitamente alinhados nas colunas.

### Formas

Utilizar:

* cantos arredondados de 10 px;
* o mesmo raio visual utilizado pela identidade da logo;
* botões em formato pill nos filtros.

### Linguagem de supermercado

Adicionar:

* banners promocionais no topo do dashboard;
* cards de produtos;
* preços em destaque;
* seções por categoria;
* seções por sabor;
* badges como "Mais vendido".

A experiência visual deve ser inspirada em supermercados brasileiros modernos, como o SuperKoch, mas sem copiar seu layout ou utilizar seus ativos.

---

# 17. Estados do sistema e feedback

| Estado                 | Implementação                                                                 |
| ---------------------- | ----------------------------------------------------------------------------- |
| Carregando             | Skeleton nas linhas das tabelas e nos cards; spinner no botão durante o envio |
| Vazio                  | Ícone + "Nenhum produto cadastrado" + botão de ação principal                 |
| Pesquisa sem resultado | "Nenhum resultado para *termo*" + botão "Limpar filtros"                      |
| Sucesso                | Toast verde através de `flash('sucesso', …)`                                  |
| Erro                   | Toast vermelho + campo destacado com mensagem abaixo                          |
| Confirmação            | Modal com nome do registro e botão para ação destrutiva                       |
| Formulário inválido    | Borda vermelha, `aria-invalid` e foco no primeiro erro                        |

---

# 18. Responsividade

```css
@media (max-width: 1200px) {
  .kpi-grid {
    grid-template-columns: repeat(2,1fr);
  }
}

@media (max-width: 900px) {
  .sidebar {
    transform: translateX(-100%);
    position: fixed;
    z-index: 40;
  }

  .sidebar.aberta {
    transform: none;
  }

  .conteudo {
    margin-left: 0;
  }
}

@media (max-width: 640px) {
  .kpi-grid {
    grid-template-columns: 1fr;
  }

  .tabela thead {
    display: none;
  }

  .tabela tr {
    display: block;
    border: 1px solid var(--cinza-200);
    border-radius: var(--radius);
    margin-bottom: 12px;
  }

  .tabela td {
    display: flex;
    justify-content: space-between;
  }

  .tabela td::before {
    content: attr(data-label);
    font-weight: 600;
    color: var(--cinza-600);
  }
}
```

O sistema deve funcionar corretamente em:

* desktop;
* notebook;
* tablet;
* celular.

No celular:

* a sidebar deve virar um menu lateral;
* as tabelas devem virar cards;
* os rótulos devem continuar visíveis;
* o grid de produtos deve passar de 4 → 2 → 1 coluna;
* os formulários devem ocupar toda a largura disponível;
* os gráficos devem redimensionar automaticamente de acordo com o container.

---

# 19. Segurança — checklist

* [x] PDO com `ERRMODE_EXCEPTION` e `EMULATE_PREPARES = false`
* [x] **Prepared statements em 100% das consultas** — nenhuma concatenação de entrada do usuário
* [x] `ORDER BY` validado através de uma lista branca de colunas permitidas
* [x] `password_hash()` ao armazenar senhas
* [x] `password_verify()` ao verificar senhas
* [x] `session_regenerate_id(true)` após o login para evitar session fixation
* [x] `require_login()` no início de toda página administrativa e de toda action
* [x] Token CSRF em todos os formulários POST
* [x] Conferência do CSRF utilizando `hash_equals()`
* [x] Saídas protegidas com `htmlspecialchars()` contra XSS
* [x] Validação e sanitização realizadas no servidor
* [x] JavaScript utilizado apenas como conveniência, nunca como única camada de segurança
* [x] Actions aceitam somente `POST`
* [x] GET nunca deve alterar dados
* [x] Erros técnicos enviados para `error_log()`
* [x] Usuário recebe somente mensagens genéricas de erro
* [x] Nenhuma credencial ou string de conexão exposta no frontend
* [x] `config/database.php` não deve ser versionado publicamente
* [x] Utilizar `.env` ou `.gitignore` para proteger informações sensíveis

---

# 20. Checklist final de verificação

## Autenticação

* `/` redireciona para o login;
* login incorreto mostra erro;
* login incorreto não cria sessão;
* login correto cria sessão;
* login correto redireciona para o dashboard;
* acesso direto a `pages/dashboard.php` sem sessão retorna ao login;
* logout destrói a sessão;
* o botão "voltar" do navegador não deve permitir acesso ao sistema após logout.

## CRUD

Para:

* produtos;
* clientes;
* vendedores;

implementar:

* listar;
* pesquisar;
* filtrar;
* ordenar;
* paginar;
* visualizar em modal;
* cadastrar;
* editar;
* excluir;
* confirmação de exclusão;
* bloqueio da exclusão quando houver vínculos que impeçam a operação.

## Relacionamentos

* notas exibem o nome do cliente e do vendedor, nunca apenas o código;
* itens das notas exibem o nome do produto;
* vendedores mostram a quantidade real de vendas relacionadas.

## Cálculos

Cada item:

```text
quantidade × preço = subtotal
```

Depois:

```text
soma dos itens = subtotal da venda
```

Aplicar o imposto:

```text
subtotal + imposto = total
```

O faturamento do dashboard deve ser:

```text
soma dos totais das notas
```

Utilizar os valores reais do banco de dados.

## Interface

Verificar:

* loading;
* estado vazio;
* erro;
* sucesso;
* máscaras de CPF;
* máscaras de CEP;
* máscara de data;
* máscara de moeda;
* layout em 1920 px;
* layout em 1366 px;
* layout em 768 px;
* layout em 375 px.

---

# SUCOS VENDAS

**Gestão inteligente para sua loja.**
