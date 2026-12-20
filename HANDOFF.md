# HANDOFF — Continuidade de trabalho entre IAs

Este arquivo permite retomar o trabalho em qualquer IA (Claude, Gemini, ChatGPT, DeepSeek, Ollama local) sem perder contexto.

## Como usar

1. Copie o conteúdo inteiro deste arquivo.
2. Cole na nova IA, junto com a frase: "Continue o trabalho descrito abaixo a partir de 'Próximos passos'."
3. Ao terminar, atualize as seções "Estado atual" e "Próximos passos" antes de encerrar.

## Objetivo

Projeto Poderoso Chefinho: assistente pessoal autônomo, com foco em custo zero (sem APIs pagas, sem assinaturas novas sem autorização expressa).

## Estado atual

- Repositório `Cloude-` existe no GitHub, mas estava vazio.
- Nenhuma instalação foi feita ainda.
- Visibilidade do repositório: pública. Pendente: torná-lo privado (o proxy desta sessão não permite essa alteração; precisa ser feita pelo dono em Settings).

## Decisões já tomadas

- Custo zero: priorizar ferramentas gratuitas e de código aberto.
- Modelos locais (ex.: Ollama) como base preferencial para continuidade.
- Nenhuma mensagem externa é enviada sem autorização ou regra previamente estabelecida.
- Nenhum dado pessoal ou institucional sensível deve ser colocado neste repositório enquanto ele estiver público.

- Modelo local padrão: qwen2.5:3b via Ollama (gratuito, local, bom em português, leve). Já instalado no DESKTOP-IFVJ28E (verificado com `ollama list`). Nenhuma instalação nova foi feita.
- NB03: comando `ollama` não encontrado no PATH (verificado). Revisar antes de usar lá.
- DESKTOP-R3MRNOI: Ollama instalado, sem modelos. Download do qwen2.5:3b travou em 'pulling manifest'. Checagem de conexão sem resposta. Pendente.
- Voz: Piper pt_BR-faber-medium. Instalada no NB03 (piper-tts 1.9.2, Python 3.12, modelo em D:\Chefinho\voz). Síntese gerou D:\Chefinho\voz\teste.wav (235 KB); qualidade ainda não ouvida.

## Próximos passos

1. Tornar o repositório privado (ação manual do dono no GitHub).
2. Definir quais instalações serão feitas e em qual máquina.
3. Instalar e testar o ambiente escolhido, registrando comandos e resultados.
4. Atualizar este arquivo a cada etapa concluída.

## Registro de progresso

| Data | Etapa | Resultado |
|------|-------|-----------|
| 2026-12-20 | Verificação inicial do repositório | Repositório vazio, sem instalações |
