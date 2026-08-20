# EcoIA

> **Estado: EM CONSTRUÇÃO · PRAZO INDEFINIDO · RESULTADO ???**

Experimento de interface conversacional para devolver perguntas, padrões e estruturas de análise. A hipótese central é tratar a IA menos como oráculo e mais como espelho: uma superfície que reorganiza o que recebeu sem esconder que toda resposta depende de contexto.

**Protótipo publicado:** https://eco-ia-ruddy.vercel.app/

## O que o código atual contém

- aplicação em Next.js 14 e React 18;
- interface conversacional em `app/page.js`;
- rota de API em `app/api/chat/route.js`;
- integração experimental com a API da Groq e o modelo `llama-3.1-8b-instant`;
- biblioteca ontológica local em `lib/ontological-library.js`;
- funções experimentais de classificação e estruturação de análises;
- white paper sobre estabilidade contextual e segurança.

## O que este repositório ainda não prova

Versões anteriores deste README descreviam ChromaDB, RAG, métricas de confiabilidade, ausência de alucinações e uma arquitetura já validada. Essas afirmações não correspondem ao código versionado atualmente.

O repositório deve ser lido como **registro de um experimento**, não como sistema confiável para aconselhamento, análise de dados ou tomada de decisão.

## Estado técnico observado

- o protótipo depende de `GROQ_API_KEY` para produzir respostas do modelo;
- existem caminhos de fallback quando a API não está disponível;
- a biblioteca ontológica é carregada localmente, sem banco vetorial;
- não há suíte de testes automatizados no estado atual;
- a rota concentra versões e responsabilidades que precisam ser consolidadas antes de uma nova etapa.

## Executar localmente

Requer Node.js 18 ou superior.

```bash
npm install
npm run dev
```

Crie `.env.local`:

```env
GROQ_API_KEY=sua_chave
```

Abra `http://localhost:3000/`.

## Perguntas em aberto

- O que exatamente a Eco deve devolver: resposta, contraponto, estrutura ou pergunta?
- Como preservar proveniência e distinguir texto autoral de geração do modelo?
- Quais protocolos são conceitos narrativos e quais são mecanismos implementados?
- Como avaliar utilidade sem declarar coerência ou confiabilidade por impressão?
- O experimento deve continuar como chatbot ou tornar-se outra espécie de interface?

## Próximo passo, se houver

Consolidar uma única rota, explicitar o contrato de resposta, adicionar testes e decidir quais conceitos pertencem ao produto antes de expandir infraestrutura.
