---

| Identificação | UC_01 - Adicionar URLs |
|------------|-----------|
| Função | O Usuário adiciona uma lista de URLs iniciais ao sistema |
| Atores | Usuário |
| Prioridade | Essencial | 
| Pré-condição | Sistema está ligado e pronto para uso |
| Pós-condição | URLs iniciais são adicionados |

#### Fluxo Principal
```
1. Usuário acessa o sistema.
2. Sistema solicita lista de URLs iniciais.
3. Usuário insere a lista de URLs iniciais.
4. Sistema valida os URLs inseridos.
5. URLs validados são adicionados ao Storage.
```

#### Fluxo Alternativo
```
4a. Sistema não valida os URLs inseridos.
4b. Sistema notifica o Usuário a não validação.
4c. Retorna ao passo 2. do Fluxo Principal.
```

---

| Identificação | UC_02 - Rastrear Página Web |
|------------|-----------|
| Função | O sistema rastreia uma página web a partir de um URL |
| Atores | Usuário |
| Prioridade | Essencial | 
| Pré-condição | Existem URLs no Storage aguardando rastreamento |
| Pós-condição | A página web é rastreada e processada |

#### Fluxo Principal
```
1. Storage de URL fornece um URL para o módulo Fetcher de HTML.
2. O Fetcher de HTML solicita ao resolvedor de DNS o endereço IP do URL.
3. O resolvedor de DNS retorna o endereço IP.
4. O Fetcher de HTML baixa o conteúdo da página no endereço IP.
5. O conteúdo baixado é armazenado no cache.
```

---

| Identificação | UC_03 - Filtragem de URLs |
|------------|-----------|
| Função | Sistema filtra os URLs extraídos |
| Atores | Usuário |
| Prioridade | Essencial | 
| Pré-condição | URLs extraídos de uma página rastreada estão disponíveis para filtragem |
| Pós-condição | A lista de URLs é filtrada de acordo com a filtragem predefinição |

#### Fluxo Principal
```
1. Módulo de filtragem solicita a lista de URLs extraídos.
2. Módulo de filtragem recebe a lista de URLs extraídos.
3. Sistema aplica regras de filtragem pré-definidas, como prefixo ou nome de domínio.
4. Sistema descarta os URL que não correspondem à filtragem.
5. A lista de URLs já filtrados é passada para o módulo de deduplicação de URL.
```

#### Fluxo Alternativo
```
3a. Sistema encontra um erro nas regras de filtragem.
3b. Sistema notifica o Usuário sobre o erro de filtragem.
3c. Usuário corrige as regras de filtragem.
3d. Retorna ao passo 3. do Fluxo Principal.
```

---

| Identificação | UC_04 - Limpar duplicatas |
|------------|-----------|
| Função | Verifica se URLs já foram registrados |
| Atores | Usuário |
| Prioridade | Não Essencial | 
| Pré-condição | Ter URLs já filtrados |
| Pós-condição | Apenas URLs não duplicados são mantidos na lista |

#### Fluxo Principal
```
1. Módulo de duplicação de URL solicita a lista de URLs filtrados.
2. Módulo de duplicação de URL recebe a lista de URLs filtrados.
3. Módulo de duplicação compara cada URL da lista com os URLs já registrados.
4. Módulo de duplicação remove URLs já registrados.
5. URLs não duplicados são adicionados à Storage de URL.
```

#### Fluxo Alternativo
```
3a. Módulo de duplicação encontra um erro ao acessar lista de URLs registrados.
3b. Sistema notifica o Usuário sobre o erro.
3c. Usuário corrige o problema com a lista de URLs já registrados.
3d. Retorna ao passo 3. do Fluxo Principal.
```

---

| Identificação | UC_05 - Armazenar URLs |
|------------|-----------|
| Função | Armazena URLs na Storage |
| Atores | Usuárioinsitrador |
| Prioridade | Essencial |
| Pré-condição | URLs já filtrados e deduplicados |
| Pós-condição |  URLs são armazenados na Storage de URL |

#### Fluxo Principal
```
1. URLs únicos são enviados para a Storage de URL.
2. Storage recebe os URL únicos.
3. O sistema armazena os URLs na Storage de URL.
```

2a. Storage de URL não está disponível.
2b. Sistema notifica o Usuário sobre a indisponibilidade.
2c. Usuário resolve o problema de disponibilidade da Storage.
2d. URLs únicos são reenviados para o Storage.
2e. Retorna ao passo 2. do Fluxo Principal.

---

| Identificação | UC_06 -  Buscar URLs |
|------------|-----------|
| Função | Sistema busca URLs do Storage |
| Atores | Usuárioinsitrador |
| Prioridade | Essencial |
| Pré-condição | Storage contém URLs a serem rastreados |
| Pós-condição | URL é enviado ao Fetcher de HTML |

#### Fluxo Principal
```
1. Módulo Fetcher de HTML solicita um URL do Storage.
2. Storage de URL seleciona o próximo URL.
3. Storage de URL envia o URL selecionado para o Fetcher de HTML.
4. Fetcher de HTML recebe o URL e inicia o processo de rastreamento.
```

#### Fluxo Alternativo
```
2a. Não há URLs disponíveis no Storage.
2b. Sistema notifica o erro para o Usuário.
2c. Usuário adiciona novos URLs iniciais ou ajusta a seleção de URLs.
2d. Retorna ao passo 2. do Fluxo Principal.
```

---

| Identificação | UC_07 -  Processar Página Rastreadas |
|------------|-----------|
| Função | Sistema processa páginas rastreadas extrai dados e links |
| Atores | Usuárioinsitrador |
| Prioridade | Essencial |
| Pré-condição | Páginas foram rastreadas e armazenadas em cache |
| Pós-condição | Dados e conteúdos extraídos armazenados |

#### Fluxo Principal
```
1. Sistema identifica uma página rastreada e armazenada em cache.
2. Sistema carrega a página do cache.
3. Sistema extrai dados da página.
4. Sistema extrai todos os links da página.
5. Sistema filtra e normaliza os links extraídos.
6. Links únicos são enviados para o Storage.
7. Dados extraídos são armazenados.
```

#### Fluxo Alternativo
```
2a. Cache está indisponível ou corrompido.
2b. Sistema notifica o Usuário sobre o problema de cache.
2c. Usuário corrige o problema de cache.
2d. Retorna ao passo 2. do Fluxo Principal.
```

---