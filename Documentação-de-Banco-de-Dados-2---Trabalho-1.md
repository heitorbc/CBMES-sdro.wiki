```sql
SELECT * FROM categoria WHERE idcategoria < 11;
SELECT * FROM empenho WHERE idempenho < 11;
SELECT * FROM equipamento WHERE idequipamento < 11;
SELECT * FROM equipe WHERE idequipe < 11;
SELECT * FROM militar WHERE idmilitar < 11;
SELECT * FROM safo_funcionario WHERE idfuncionario < 11;
SELECT * FROM safo_lotacao WHERE idlotacao < 11;
SELECT * FROM safo_posto_graducao WHERE idpostograducao < 11;
SELECT * FROM sco WHERE idsco < 11;
SELECT * FROM status WHERE idstatus < 11;
SELECT * FROM tipocombustivel WHERE idtipocombustivel < 11;
SELECT * FROM tipoviatura WHERE idtipoviatura < 11;
SELECT * FROM unidade WHERE idunidade < 11;
SELECT * FROM viatura WHERE idviatura < 11;
```

```sql
CREATE VIEW dados_essenciais_das_viaturas AS SELECT isalocado, iscbmes, marca, modelo, capagua, cappessoas FROM viatura;
CREATE VIEW dados_essenciais_das_unidades AS SELECT nome, idcomandante, idsubcomandante FROM unidade;
CREATE VIEW dados_essenciais_das_equipamentos AS SELECT nome, marca, isalocado, idunidade, idviatura FROM equipamento;
```

