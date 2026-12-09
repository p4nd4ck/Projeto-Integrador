# Sistema de Gestão de Dívidas

Projeto integrador acadêmico desenvolvido em Java, com persistência em MySQL. O sistema roda no terminal e permite cadastrar e consultar clientes, consultar produtos, registrar compras/dívidas, quitar dívidas, excluir clientes e emitir o extrato do cliente.

## Funcionalidades

1. **Cadastrar cliente** — nome, contato, endereço, CPF, RG e data de nascimento.
2. **Consultar cliente** — busca pelo nome e exibição das informações.
3. **Consultar produtos** — lista os produtos cadastrados no banco.
4. **Adicionar compra** — registra uma dívida associada a um cliente e a um produto.
5. **Quitar dívida** — registra pagamento parcial ou total.
6. **Excluir cliente** — remove o cliente do sistema.
7. **Extrato do cliente** — histórico de dívidas e pagamentos.

## Estrutura

```text
PI/
├── lib/
│   └── mysql-connector-j-9.2.0.jar
├── scripts/
│   └── Projeto Integrador.session.sql   # Criação do banco e produtos iniciais
└── src/
    ├── App.java                        # Menu principal (terminal)
    ├── dao/                            # Acesso ao MySQL (JDBC)
    ├── model/                          # Cliente, Divida, Produto, Quitacao
    └── service/                        # Regras e interação com o usuário
```

## Como executar

Pré-requisitos:

- JDK 17 ou superior (o código usa sintaxe de `switch` com setas).
- MySQL Server em execução local.

Passos:

1. Crie o banco executando o script `PI/scripts/Projeto Integrador.session.sql` no MySQL. Atenção: o script apaga e recria o banco `gestao_dividas`.
2. Confira as credenciais de conexão em `PI/src/dao/AbstractDAO.java` e ajuste para o seu MySQL local. Não publique credenciais reais.
3. Compile e execute a partir da pasta `PI`:

```bash
cd PI
javac -cp lib/mysql-connector-j-9.2.0.jar -d bin src/App.java src/dao/*.java src/model/*.java src/service/*.java
java -cp "bin;lib/mysql-connector-j-9.2.0.jar" App
```

No Linux/macOS, troque o `;` do classpath por `:`.

## Melhorias futuras

- Interface gráfica.
- Autenticação de usuários.
- Validação mais completa dos dados de entrada.

## Autores

- Aline Fabiana de Almeida Mantovani Cipolla
- Everson Bustillos Calizaya
- Lucas Henrique Bastos Martins
- Luciana Correa Ferreira
- Vitor Emanuel de Souza

## Licença

MIT License.
