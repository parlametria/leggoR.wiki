# How it works

## Events
All events are listed in [R/config/environment_senado.R](https://github.com/analytics-ufcg/agora-digital/blob/master/data/environment_camara.json) and `R/config/environment_camara.R`, in the following format:

```json
"eventos": [
    {"evento": "apresentacao_pl", "regex": "^este processo contem"},
    {"evento": "recebimento_comissao", "regex": "recebido na|nesta comissao"},
    {"evento": "aprovacao_parecer", "code": 89},
    {"evento": "designado_relator", "code": 91},
]
```
When an event can be tracked in the passage bill by the id, the json object will have the field `code`, when can be only tracked by the text on the bill passage, the field will be the `regex`.

## How it works

### Senado

### Camara
