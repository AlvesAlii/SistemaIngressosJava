<picture><source media="(prefers-color-scheme: dark)" srcset="docs/capa-escuro.svg"><img src="docs/capa-claro.svg" alt="Sistema de Ingressos: eventos e valores normal, meia e VIP" width="640"></picture>

# Sistema de Ingressos

Aplicação desktop para cadastrar eventos e consultar o valor dos ingressos. Projeto da faculdade para praticar orientação a objetos.

A classe abstrata `Ingresso` define `calcularValor()`, e cada tipo tem a sua regra:

| Tipo | Valor |
|---|---|
| Normal | Valor base |
| Meia | 50% do valor base |
| VIP | 150% do valor base |

**Feito com:** Java 23, Swing, JDBC e MySQL.

## Como rodar

1. Execute `CadastroEventos.sql` no MySQL local.
2. Ajuste usuário e senha do banco em `src/JDBC/ConnectionFactory.java` e `src/Dao/IngressosDAO.java`.
3. Abra o projeto no NetBeans e execute. A tela inicial é `View/MenuPrincipal.java`.
