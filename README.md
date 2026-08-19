# aios-daily-loop

4 skills que completam o loop diario do kit [AIS-OS](https://github.com/nateherkai/AIS-OS): semana, dia, meio do dia, fim do dia.

| Skill | O que faz |
|---|---|
| `/plan-week` | Planeja a semana: le o plano anterior, as notas diarias e suas prioridades, entrevista voce se algo estiver vago, e escreve o plano da semana. |
| `/start-day` | Abre o dia: le o plano da semana e a nota de ontem, pergunta como voce esta, e escreve o plano de hoje em blocos de tempo com a primeira acao clara. |
| `/update-day` | Ajusta o meio do dia: compara o que foi feito com o plano da manha, pergunta o que mudou, destrava decisoes paradas e replaneja as horas restantes. |
| `/end-day` | Fecha o dia: passada rapida de feito / nao feito, lista o que rola para amanha e encerra a nota. |

As quatro skills escrevem em uma pasta `planning/` (`planning/weeks/` e `planning/days/`), criada automaticamente na primeira execucao. O kit ja antecipa esse tipo de crescimento no `EXPANSIONS.md` dele; esta e uma extensao natural da estrutura.

## Instalacao (recomendada): por prompt

Abra o Claude Code dentro do seu AIS-OS e cole:

```
Instala as skills deste repositorio no meu AIS-OS: https://github.com/dom-org/aios-daily-loop
```

O Claude Code vai clonar o repositorio, copiar as 4 pastas de skills para o seu `.claude/skills/` e confirmar a instalacao.

## Instalacao manual

Baixe este repositorio (Code > Download ZIP) e copie as 4 pastas de `.claude/skills/` (`plan-week`, `start-day`, `update-day`, `end-day`) para a pasta `.claude/skills/` do seu AIS-OS.

## Requisitos

- O kit [AIS-OS](https://github.com/nateherkai/AIS-OS) instalado.
- Onboarding rodado (`/onboard`), para que `context/priorities.md` e os demais arquivos de contexto existam.

## Como usar

O ciclo:

- **Segunda:** `/plan-week`
- **Toda manha:** `/start-day`
- **Meio do dia (quantas vezes precisar):** `/update-day`
- **Toda noite:** `/end-day`

## Creditos

Skills criadas pela DOM como extensao do kit [AIS-OS do Nate Herk](https://github.com/nateherkai/AIS-OS), companion da masterclass dele. Licenca MIT, igual ao kit.
