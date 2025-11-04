Siga os passos abaixo para subir o ambiente e popular o banco de dados com os dados iniciais:

```bash
# Clone o repositório
git clone https://github.com/Mathwesm/Gerenciamento-Banco-de-dados.git

# Acesse o diretório do projeto
cd Gerenciamento-Banco-de-dados

# Suba os containers
docker compose up -d
```

Depois que os containers estiverem em execução, conecte-se ao banco de dados e execute o script [insert_datasets.sql](https://github.com/Mathwesm/Gerenciamento-Banco-de-dados/blob/main/scripts/insert_datasets.sql)

Pronto! 🎉
O banco de dados estará populado e pronto para uso.
