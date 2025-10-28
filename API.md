### API

Nossa dupla escolheu usar uma API que nos entrega imagens do jogo The Binding of Isaac. Será utilizado as seguintes imagens:

- Imagens dos personagens.
- Imagens dos chefes.
- Imagens dos itens.
- Capítulos para filtrar pesquisa.

O acesso para a API se encontra abaixo:

[API THE BINDING OF ISAAC](https://bindingofisaac.docs.apiary.io/#)


- Métodos Disponíveis:
A nossa API não possui métodos de autenticação, todavia ela possui um método principal, este sendo o "GET" (um tipo de método de requisição HTTP usado para solicitar dados de um recurso especificado), que é utilizado para retornar uma lista como a dos bosses, capítulos, personagens, ambientação, etc. Resumidamente, sendo utilizada em todas as listas.

- Endpoints que serão aplicados:
 
| Categoria | Endpoint | Método | Uso |
|------------|-----------|--------|-----|
| Bosses | `/bosses` | GET | Listar todos os bosses |
| Bosses | `/bosses/{id}` | GET | Detalhar um boss específico |
| Characters | `/characters` | GET | Listar todos os personagens |
| Characters | `/characters/{id}` | GET | Detalhar um personagem específico |
| Items | `/items` | GET | Listar todos os itens |
| Items | `/items/{id}` | GET | Detalhar um item específico |
| Chapters | `/chapters` | GET | Listar todos os capítulos |

Optamos por estes recursos afim de entregar respostas e tirar dúvidas sobre assuntos pertinentes aos novos jogadores, além de, não exceder de informações que para muitos não serão uteis. 

---

## Estrutura dos métodos e dados

### Bosses — Listar todos (`GET /bosses`)

**Parâmetros:** Nenhum.

**Exemplo de resposta:**
```json
[
  {
    "id": 1,
    "name": "Monstro",
    "chapter": 1,
    "image": "https://api.bindingofisaac.com/images/monstro.png"
  }
]
```

**Atributos principais:**
| Nome | Tipo | Descrição |
|------|------|-----------|
| id | int | Identificador único do boss |
| name | string | Nome do boss |
| chapter | integer | Capítulo onde o boss aparece |
| image | string (URL) | Imagem ilustrativa do boss |

---

### Bosses(Retrieve) — Especificar um boss (`GET /bosses/{id}`)

**Parâmetro:** `id` (int, obrigatório)

**Exemplo de resposta:**
```json
{
  "id": 12,
  "name": "Mom's Heart",
  "chapter": 4,
  "image": "https://api.bindingofisaac.com/bosses/moms_heart.png",
  "description": "Final boss of the Womb chapter.",
  "hp": 1500,
  "drops": ["Heart2", "SoulHeart", "The Polaroid"]
}
```

**Atributos:**
| Nome | Tipo | Descrição |
|------|------|-----------|
| id | int | Identificador |
| name | string | Nome do boss |
| description | string | Descrição |
| hp | integer | Pontos de vida |
| drops | array | Itens deixados |
| image | string | Imagem |

---

### Characters — Listar todos (`GET /characters`)

**Parâmetros:** Nenhum.

**Exemplo:**
```json
[
  {
    "id": 1,
    "name": "Isaac",
    "description": "The default playable character.",
    "image": "https://api.bindingofisaac.com/isaac.png"
  }
]
```

**Atributos:**
| Nome | Tipo | Descrição |
|------|------|-----------|
| id | int | Identificador |
| name | string | Nome |
| description | string | Breve explicação |
| image | string | URL da imagem |

---

###  Characters — Especificar o personagem (`GET /characters/{id}`)

**Parâmetro:** `id` (int, obrigatório)

**Exemplo:**
```json
{
  "id": 2,
  "name": "Magdalene",
  "hp": 4,
  "speed": 0.85,
  "starting_items": ["Yum Heart"],
  "image": "https://api.bindingofisaac.com/characters/magdalene.png"
}
```

**Atributos:**
| Nome | Tipo | Descrição |
|------|------|-----------|
| name | string | Nome |
| hp | int | Corações iniciais |
| speed | double | Velocidade base |
| starting_items | array | Itens iniciais |
| image | string | Imagem |

---

###  Items — Listar todos (`GET /items`)

**Parâmetros:** Nenhum.

**Exemplo:**
```json
[
  {
    "id": 1,
    "name": "The Inner Eye",
    "type": "Passive",
    "image": "https://api.bindingofisaac.com/items/inner_eye.png"
  }
]
```

**Atributos:**
| Nome | Tipo | Descrição |
|------|------|-----------|
| id | int | Identificador |
| name | string | Nome |
| type | string | Tipo |
| image | string | URL da imagem |

---

### Items — Detalhar item (`GET /items/{id}`)

**Parâmetro:** `id` (int, obrigatório)

**Exemplo:**
```json
{
  "id": 1,
  "name": "The Inner Eye",
  "type": "Passive",
  "description": "Triple shot.",
  "image": "https://api.bindingofisaac.com/items/inner_eye.png"
}
```

**Atributos:**
| Nome | Tipo | Descrição |
|------|------|-----------|
| id | int | Identificador |
| name | string | Nome |
| type | string | Tipo |
| description | string | Descrição |
| image | string | Imagem |

---

## Chapters — Listar todos (`GET /chapters`)
 
*Esses dados serão usados como **filtro de busca** nas telas de bosses, personagens ou itens.*

**Exemplo de resposta:**
```json
[
  {
    "id": 1,
    "name": "The Basement",
    "floors": 2,
    "image": "https://api.bindingofisaac.com/chapters/basement.png"
  }
]
```

| Nome | Tipo | Descrição |
|------|------|-----------|
| `id` | int | Identificador único do capítulo |
| `name` | string | Nome do capítulo |
| `floors` | int | Número de andares dentro do capítulo |
| `image` | string | Imagem ilustrativa |

---