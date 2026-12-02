# Conteúdo modularizado

  --custom "mulher ruiva, 30 anos, lendo livro" \
  --format square
```

## Nivel De Humanizacao

Controle quanto "imperfeicao" injetar:

| Nivel | Efeito |
|-------|--------|
| `ultra` | Maximo realismo — parece 100% foto de celular |
| `natural` (padrao) | Equilibrio perfeito entre qualidade e realismo |
| `polished` | Mais limpo, ainda natural mas com mais cuidado estetico |
| `editorial` | Estilo revista, natural mas com producao |

```bash
python <skill-root>/scripts\generate.py \
  --prompt "..." --humanization natural
```

## Hora Do Dia

A iluminacao muda drasticamente:

| Opcao | Descricao |
|-------|-----------|
| `morning` | Luz matinal suave, tons frios-quentes |
| `golden-hour` | Por-do-sol/nascer, tons dourados |
| `midday` | Luz dura do meio-dia, sombras marcadas |
| `overcast` | Dia nublado, luz difusa uniforme |
| `night` | Iluminacao artificial, tons quentes |
| `indoor` | Luz de interiores, mista |

## Geracao Em Lote

Para gerar multiplas variacoes:

```bash
python <skill-root>/scripts\generate.py \
  --prompt "..." --variations 4 --format square
```

## Instagram Skill

Gere imagens e publique apenas com autorizacao explicita para a publicacao:
1. Use `ai-studio-image` para gerar a foto
2. Use `instagram` skill para publicar com caption otimizada

## Canva Integration

As imagens geradas podem ser enviadas para o Canva para adicao de texto/branding.

## Troubleshooting

| Problema | Solucao |
|----------|---------|
| `GEMINI_API_KEY not found` | Configure a variavel de ambiente ou crie `.env` |
| `quota exceeded` | Aguarde reset do rate limit ou upgrade do plano |
| `image blocked` | Ajuste o prompt — pode conter conteudo restrito |
| `low quality output` | Aumente humanization para `ultra`, tente outro modelo |

## Referencias

Para guias detalhados, consulte:
- `references/setup-guide.md` — Instalacao e configuracao completa
- `references/prompt-engineering.md` — Tecnicas avancadas de prompt para imagens humanizadas
- `references/api-reference.md` — Documentacao da API do Google AI Studio

## Best Practices

- Provide clear, specific context about your project and requirements
- Review all suggestions before applying them to production code
- Combine with other complementary skills for comprehensive analysis

## Common Pitfalls

- Using this skill for tasks outside its domain expertise
- Applying recommendations without understanding your specific context
- Not providing enough project context for accurate analysis

## Related Skills

- `comfyui-gateway` - Complementary skill for enhanced analysis
- `image-studio` - Complementary skill for enhanced analysis
- `stability-ai` - Complementary skill for enhanced analysis

## Limitations
- Use this skill only when the task clearly matches the scope described above.
- Do not treat the output as a substitute for environment-specific validation, testing, or expert review.
- Stop and ask for clarification if required inputs, permissions, safety boundaries, or success criteria are missing.

## Limites do snapshot e autorizacao

Modelos, precos e recursos citados sao historicos e nao foram verificados no servico. Consulte https://ai.google.dev/gemini-api/docs/image-generation e a tabela de precos antes de usar. Toda chamada exige --force-paid como confirmacao de custo; nenhum modelo e garantido gratuito. O contador diario e local, aproximado, sem atomicidade, e nao limita a conta nem custos de falhas/retries ou diretorios alternativos.

Nao envie imagens pessoais, prompts confidenciais ou referencias sem autorizacao para processamento externo. Prompts e metadados sao gravados localmente: proteja a pasta de saida. Resultados sao sinteticos; realismo nao garante fidelidade, texto correto ou proveniencia fotografica. Multi-turn, thinking e grounding descritos nao sao implementados pela CLI. Nao publique automaticamente. Use um ambiente virtual e caminhos reais no lugar de <skill-root>; proteja e exclua .env do Git. Evite humanizar o prompt duas vezes: generate.py ja aplica o motor.
