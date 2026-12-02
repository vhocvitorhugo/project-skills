# Conteúdo modularizado

   1. stability-ai versao arte
   2. ai-studio-image versao humanizada
   3. Ajuste de estilo/iluminacao
```

---

## Post Instagram

```
Usuario: "imagem para post de lancamento do produto Auri"

→ image-studio decide: foto realista de produto com pessoa
→ ai-studio-image: "pessoa segurando dispositivo Alexa,
   ambiente moderno, luz natural, expressao animada"
→ Resultado: foto humanizada pronta para Instagram
```

## Thumbnail Youtube

```
Usuario: "thumbnail para video de IA com impacto"

→ image-studio decide: arte digital de alto impacto
→ stability-ai ultra: "AI robot face, glowing eyes,
   dark background, dramatic lighting, digital art, 4k"
→ Resultado: thumbnail atraente e profissional
```

## Foto De Perfil

```
Usuario: "foto profissional para LinkedIn"

→ image-studio decide: foto realista de pessoa
→ ai-studio-image template "linkedin-headshot":
   "homem profissional, terno azul, fundo neutro,
   luz de estudio, expressao confiante"
→ Resultado: headshot convincente
```

---

## 3. Fallback E Redundancia

```
Se ai-studio-image falha (limite diario, erro de API):
  → Tentar stability-ai modo ultra com prompt adaptado
  → Informar usuario sobre mudanca de modelo

Se stability-ai falha (créditos insuficientes):
  → Tentar ai-studio-image com prompt adaptado
  → Se mesmo tipo nao suportado: orientar sobre recarga

Se ambos falham:
  → Gerar prompt detalhado que usuario pode usar manualmente
  → Sugerir DALL-E, Midjourney, Leonardo AI como alternativas
```

---

## 4. Localizacao Das Skills

```
ai-studio-image:
  Path: `11-ia-agentes-e-prompts/llms-e-mlops/ai-studio-image/`
  Gerar: `python scripts/generate.py [--template T] [--prompt P]`

stability-ai:
  Path: `07-video-audio-e-apresentacoes/video-e-midia-geral/stability-ai/`
  Gerar: `python generate.py [MODE] --prompt P --style S`
```

## Best Practices

- Provide clear, specific context about your project and requirements
- Review all suggestions before applying them to production code
- Combine with other complementary skills for comprehensive analysis

## Common Pitfalls

- Using this skill for tasks outside its domain expertise
- Applying recommendations without understanding your specific context
- Not providing enough project context for accurate analysis

## Related Skills

- `ai-studio-image` - Complementary skill for enhanced analysis
- `comfyui-gateway` - Complementary skill for enhanced analysis
- `stability-ai` - Complementary skill for enhanced analysis

## Limitations
- Use this skill only when the task clearly matches the scope described above.
- Do not treat the output as a substitute for environment-specific validation, testing, or expert review.
- Stop and ask for clarification if required inputs, permissions, safety boundaries, or success criteria are missing.
