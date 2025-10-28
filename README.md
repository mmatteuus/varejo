
PDV de Varejo (Java)
apresentação técnica.

PDV desktop para lojas de varejo com foco em checkout rápido, integração com periféricos e DB externo.

## Principais recursos
- Venda no balcão com leitor de código de barras.
- Integração com **balança**, **impressora** e periféricos de loja (JavaPOS/serial).
- Etiquetas e códigos de barras.
- Banco **MySQL/PostgreSQL** (opera com dados centralizados).
- Relatórios de vendas e auditoria básica.

## Arquitetura 
- **Linguagem/UI:** Java (Swing).
- **Periféricos:** JavaPOS / Serial (quando aplicável).
- **Persistência:** JDBC + pool de conexões.
- **Relatórios/Impressão:** Jasper/ESC-POS (conforme ambiente).
