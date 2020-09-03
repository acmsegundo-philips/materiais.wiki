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

_Olá, Jerusa!_

_Agora a mensagem de erro não está aparecendo e tela de leitura dos cartões é  exibida de acordo com o solicitado._

**Defect**\
Type: _Falha de Programação_\
Language: _JavaScript_\
Solution: _Tratamento de um erro na function MinhaClasse.minhaFunction que gerava uma exceção e impedia a abertura da tela_\
Responsible: _Amanda Segundo_\
Date: _01/jan/2020_\
Commit: _https://github.com/philips-emr/tasy/commit/806iuofddsselk557791e0b065d099_\
Evidence: _\\\whebs05.whebdc.com.br\ordem_servico\OS_evidence.png_\\

**Test Cases**\
- _Abrir a função Master Person Index_
- _Selecionar uma Pessoa_
- _Ir na tab Records > Insurance Holder_
- _Clicar em Read the Card_

**Videos**\
Before: _\\\whebs05.whebdc.com.br\ordem_servico\OS_antes.exe_\
After: _\\\whebs05.whebdc.com.br\ordem_servico\OS_depois.exe_

**Commits**\
_Front-end_\
  Dev: _https://github.com/philips-emr/tasy/pull/333333_\
  1776: _https://github.com/philips-emr/tasy/pull/333333_\
  1775: _https://github.com/philips-emr/tasy/pull/333333_\
  1774: _https://github.com/philips-emr/tasy/pull/333333_

_Back-end\
  Dev: _https://github.com/philips-emr/tasy/pull/333333_\
  1776: _https://github.com/philips-emr/tasy/pull/333333_\
  1775: _https://github.com/philips-emr/tasy/pull/333333_\
  1774: _https://github.com/philips-emr/tasy/pull/333333_

_PL-SQL Objects_\
  Dev: _https://github.com/philips-emr/tasy/pull/333333_\
  1776: _https://github.com/philips-emr/tasy/pull/333333_\
  1775: _https://github.com/philips-emr/tasy/pull/333333_\
  1774: _https://github.com/philips-emr/tasy/pull/333333_

**Other changes**\
Update DIC_OBJETO 333333\
Insert DIC_OBJETO_PARAM 333333
