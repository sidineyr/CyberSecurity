# CyberSecurity — questionário exploratório

Material de estudo de Sidiney Rodrigues sobre hábitos e experiências de segurança digital. A implementação disponível lê perguntas de um arquivo, apresenta alternativas no terminal e grava as respostas em CSV.

## O que existe

- pergunta_resposta.py: leitura, apresentação e gravação de respostas;
- pesquisahack.csv: perguntas e alternativas, organizadas em linhas de texto;
- resultado_interacao.csv: arquivo histórico, sem proveniência documentada nesta revisão.

Apesar da extensão CSV, pesquisahack.csv é lido linha a linha; não é uma tabela convencional com uma pergunta por registro. O programa não corrige respostas, calcula risco, verifica dispositivos ou comprova que houve ataque.

## Executar

Requer Python 3 e apenas a biblioteca padrão. Na pasta do projeto:

    python3 pergunta_resposta.py

O programa cria respostas_usuario.csv no diretório atual. Uma nova execução substitui esse arquivo; mova ou renomeie uma saída que queira manter antes de executar novamente.

## Uso e limites

Use perguntas selecionadas para iniciar uma conversa sobre segurança digital. É um questionário exploratório, sem estudo de validade apresentado, amostragem, consentimento de pesquisa ou análise estatística documentados. Não o apresente como instrumento validado ou como pesquisa concluída.

O script não envia respostas pela rede. Os arquivos locais podem registrar experiências pessoais: use respostas fictícias em demonstrações e não publique respostas de participantes no GitHub. Os arquivos históricos não são tratados como dados sintéticos sem indicação da sua origem.

Concepção e organização: Sidiney Rodrigues. Condições do código em LICENSE.md. Para uma atividade orientada de alfabetização digital, conheça [BB](https://sidineyr.github.io/bb/).

## English

An exploratory terminal questionnaire about digital-security experiences. The script reads the supplied questions and overwrites a local response CSV; it does not diagnose attacks or calculate validated risk. No completed empirical study is documented. Use fictional responses for demonstrations and keep participant responses private.

## Español

Cuestionario exploratorio en la terminal sobre experiencias de seguridad digital. El script lee las preguntas y sustituye un CSV local de respuestas; no diagnostica ataques ni calcula un riesgo validado. No se documenta un estudio empírico concluido. Use respuestas ficticias en demostraciones y mantenga privadas las respuestas de participantes.
