# readme.md


## Endpoints principais

### Cadastro de usuário
**POST /usuarios/registro**

```json
{
  "username": "usuario1",
  "password": "senha123",
  "cep": "36000000",
  "numero": "100",
  "complemento": "apto 1"
}
```

### Listar usuarios

### Editar usuarios

## Como reproduzir o erro ao tentar deletar o usuário logado

1. Faça login e obtenha o token JWT.
2. Tente deletar o usuário logado usando o endpoint DELETE e passando o próprio username.
3. A API irá retornar:
```json
{
  "detail": "Você não pode deletar a si mesmo."
}





```
calculadorav6/
| --app/
|  | --__init__.py
|  | --main.py
|  | --config.py
|  | --auth.py
|  | --database.py
|  | --models.py
|  | --routers/
|  |   | -- __init__.py
|  |   | -- calculadora.py
|  |   | -- usuarios.py
|--requirements.txt
|--readme.md
```