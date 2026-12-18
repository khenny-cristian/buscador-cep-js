<div align="center">
  <h1>Buscador de CEP</h1>
  <p>Consulta endereços pelo CEP sem botão, disparando no evento <code>blur</code> via API do ViaCEP.</p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
</div>

```mermaid
graph LR
  A[Input #cep] -->|blur| B[Regex /\D/g] -->|8 dígitos| C[Fetch ViaCEP] --> D[Preenche Tela]
```

> [!TIP]
> Teste rapidamente digitando `01001000` (Praça da Sé - SP) e clicando fora do campo.

## Status e Roadmap
- [x] Busca automática ao sair do campo e limpeza com Regex
- [x] Tratamento de erros (`try/catch`) e reset dos campos antigos
- [ ] Salvar últimas buscas no `localStorage`

| Endpoint | Campos retornados |
| :--- | :--- |
| `GET https://viacep.com.br/ws/{cep}/json/` | `logradouro`, `bairro`, `localidade`, `uf` |

<details><summary>Como rodar localmente</summary>

```bash
git clone https://github.com/khenny-cristian/buscador-cep-js.git && cd buscador-cep-js
```
</details>

Feito por [Khenny Cristian](https://www.linkedin.com/in/khenny-cristian/)
