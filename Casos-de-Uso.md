* Armazenar URLs

* Buscar URLs

* Limpar duplicatas

---

| Identificação | UC_01 - Armazenar URLs |
|------------|-----------|
| Função | Solicita um ou mais livros na biblioteca |
| Atores | Bibliotecária e Aluna |
| Prioridade | Essencial |
| Pré-condição | O usuário deve estar cadastrado no sistema da biblioteca |
| Pós-condição | Sistema guarda informações sobre o empréstimo |

#### Fluxo Principal

```
1. Aluna faz a autenticação.
2. Aluna busca pelo livro desejado no catálogo da biblioteca.
3. Aluna localiza o livro na prateleira.
4. Aluna leva o livro até a recepção.
5. Bibliotecária registra o empréstimo do livro no sistema e informa o prazo de devolução.
```

#### Fluxo Alternativo

```
1. Aluna não encontra o livro desejado no catálogo da biblioteca.
2. Aluna busca por outro livro.
3. Aluna localiza o livro na prateleira.
4. Aluna leva o livro até a recepção.
5. Aluna faz a autenticação.
6. Bibliotecária registra o empréstimo do livro no sistema e informa o prazo de devolução.
```

---
| Identificação | UC_02 -  Buscar URLs |
|------------|-----------|
| Função | Cadastrar o aluno caso necessário |
| Atores | Bibliotecária e Aluna |
| Prioridade | Essencial |
| Pré-condição | Não ter cadastro ativo |
| Pós-condição | O sistema registra informações de cadastro do solicitante |

#### Fluxo Principal

```
1. Bibliotecária inicializa o cadastro no sistema.
2. Bibliotecária solicita as informações da aluna
3. Aluna insere suas informações.
4. Sistema verifica as informações inseridas.
5. Sistema confirma o cadastro.
```

#### Fluxo Alternativo

```
5. Se a aluna já possuir cadastro
- 5.1. Sistema alertará sobre o cadastro existente.
- 5.2. Bibliotecária apenas confirma o cadastro da aluna no sistema.
```

---

| Identificação | UC_03 - Limpar duplicatas |
|------------|-----------|
| Função | Verifica se URLs já foram registrados |
| Atores | Módulo de duplicação |
| Prioridade | Não Essencial | 
| Pré-condição | Ter URLs já filtrados |
| Pós-condição | Apenas URLs não duplicados são mantidos na lista |

#### Fluxo Principal

```
1. Módulo de duplicação de URL solicita a lista de URLs filtrados.
2. Módulo de duplicação de URL recebe a lista de URLs filtrados.
3. Módulo compara cada URL da lista com os URLs já registrados.
4. Módulo remove URLs já registrados.
5. URLs não duplicados são adicionados à fronteira de URL.
```