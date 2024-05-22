---

| Identificação | UC_01 - Adicionar URLs |
|------------|-----------|
| Função | O administrador adiciona uma lista de URLs iniciais ao sistema |
| Atores | Administrador |
| Prioridade | Não Essencial | 
| Pré-condição | Ter URLs já filtrados |
| Pós-condição | Apenas URLs não duplicados são mantidos na lista |

#### Fluxo Principal

```
1. Módulo de duplicação de URL solicita a lista de URLs filtrados.
2. Módulo de duplicação de URL recebe a lista de URLs filtrados.
3. Módulo de duplicação compara cada URL da lista com os URLs já registrados.
4. Módulo de duplicação remove URLs já registrados.
5. URLs não duplicados são adicionados à fronteira de URL.
```

---

| Identificação | UC_03 - Limpar duplicatas |
|------------|-----------|
| Função | Verifica se URLs já foram registrados |
| Atores | Administrador |
| Prioridade | Não Essencial | 
| Pré-condição | Ter URLs já filtrados |
| Pós-condição | Apenas URLs não duplicados são mantidos na lista |

#### Fluxo Principal

```
1. Módulo de duplicação de URL solicita a lista de URLs filtrados.
2. Módulo de duplicação de URL recebe a lista de URLs filtrados.
3. Módulo de duplicação compara cada URL da lista com os URLs já registrados.
4. Módulo de duplicação remove URLs já registrados.
5. URLs não duplicados são adicionados à fronteira de URL.
```

---

| Identificação | UC_04 - Armazenar URLs |
|------------|-----------|
| Função | Armazena URLs na fronteira |
| Atores | Adminsitrador |
| Prioridade | Essencial |
| Pré-condição | URLs já filtrados e deduplicados |
| Pós-condição |  URLs são armazenados na fronteira de URL |

#### Fluxo Principal

```
1. URLs únicos são enviados para a fronteira de URL.
2. Fronteira recebe os URL únicos.
3. O sistema armazena os URLs na fronteira de URL.
```

---

| Identificação | UC_05 -  Buscar URLs |
|------------|-----------|
| Função | Sistema busca URLs da fronteira de URL |
| Atores | Adminsitrador |
| Prioridade | Essencial |
| Pré-condição | Fronteira de URL contém URLs a serem rastreados |
| Pós-condição | URL é enviado ao buscador de HTML |

#### Fluxo Principal

```
1. Módulo buscador de HTML solicita um URL da fronteira de URL.
2. Fronteira de URL aplica suas políticas de priorização para selecionar o próximo URL.
3. Fronteira de URL envia o URL selecionado para o buscador de HTML.
4. Buscador de HTML recebe o URL e inicia o processo de rastreamento.
```