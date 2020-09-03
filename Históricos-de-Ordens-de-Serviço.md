# Históricos de Ordens de Serviço

Os históricos de Ordens de Serviços têm como objetivos:
* Registrar o andamento do trabalho
* Documentar trabalhos finalizados
* Dialogar com outros colaboradores.

Os principais históricos usados por programadores são:
* Diálogo interno na Philips
* Informações relevantes da OS
* Teste unitário/Teste do programador

# Diálogo interno na Philips

## Template - Detalhes técnicos
Deve ser usado ao concluir uma ordem de serviço.

### Template

Explique brevemente o que foi feito na OS e confirme que a implementação está de acordo com o que foi solicitado.

**Defect**\
Type: \
Language: \
Solution: \
Responsible: \
Date: \
Commit: \
Evidence: 

**Test Cases**

**Videos**\
Before:\
After:

**Commits**\
_Front-end_\
  Dev:  \
  1776: \
  1775: \
  1774: 

_Back-end_\
  Dev:  \
  1776: \
  1775: \
  1774: 

_PL-SQL Objects_\
  Dev:  \
  1776: \
  1775: \
  1774: 

**Other changes**

### Template preenchido

Olá, Jerusa!

Agora a mensagem de erro não está aparecendo e tela de leitura dos cartões é  exibida de acordo com o solicitado.

**Defect**\
Type: Falha de Programação\
Language: JavaScript\
Solution: Tratamento de um erro na function MinhaClasse.minhaFunction que gerava uma exceção e impedia a abertura da tela\
Responsible: Amanda Segundo\
Date: 01/jan/2020\
Commit: https://github.com/philips-emr/tasy/commit/806iuofddsselk557791e0b065d099 \
Evidence: \\\whebs05.whebdc.com.br\ordem_servico\OS_evidence.png

**Test Cases**
- Abrir a função Master Person Index
- Selecionar uma Pessoa
- Ir na tab Records > Insurance Holder
- Clicar em Read the Card

**Videos**\
Before: \\\whebs05.whebdc.com.br\ordem_servico\OS_antes.exe\
After: \\\whebs05.whebdc.com.br\ordem_servico\OS_depois.exe

**Commits**\
_Front-end_\
Dev: https://github.com/philips-emr/tasy/pull/333333 \
1776: https://github.com/philips-emr/tasy/pull/333333 \
1775: https://github.com/philips-emr/tasy/pull/333333 \
1774: https://github.com/philips-emr/tasy/pull/333333

_Back-end_\
Dev: https://github.com/philips-emr/tasy-backend/pull/333333 \
1776: https://github.com/philips-emr/tasy-backend/pull/333333 \
1775: https://github.com/philips-emr/tasy-backend/pull/333333 \
1774: https://github.com/philips-emr/tasy-backend/pull/333333

_PL-SQL Objects_\
Dev: https://github.com/philips-emr/tasy-plsql-objects/pull/333333 \
1776: https://github.com/philips-emr/tasy-plsql-objects/pull/333333 \
1775: https://github.com/philips-emr/tasy-plsql-objects/pull/333333 \
1774: https://github.com/philips-emr/tasy-plsql-objects/pull/333333

**Other changes**\
Update DIC_OBJETO 333333\
Insert DIC_OBJETO_PARAM 333333

