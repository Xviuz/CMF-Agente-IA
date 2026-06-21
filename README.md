# CMF-Agente-IA
Agente especializado en seguros y normativa CMF chilena construido con LangGraph, Chroma y embeddings BGE-M3. Utiliza RAG local sobre documentos regulatorios, LLMs ejecutados localmente mediante KoboldCpp y búsqueda web restringida a CMF Chile cuando la información no está disponible en la base documental.

# CMF-Agent

Agente de IA especializado en seguros, intermediación y normativa de la Comisión para el Mercado Financiero (CMF) de Chile.

El proyecto combina RAG local, embeddings BGE-M3, LangGraph y modelos de lenguaje ejecutados localmente para responder consultas basadas en documentación regulatoria oficial, minimizando alucinaciones y manteniendo trazabilidad documental.

## Características

- RAG local sobre documentos CMF
- Embeddings BGE-M3 ejecutados localmente
- Vector Store persistente mediante ChromaDB
- LangGraph para orquestación del flujo del agente
- Compatibilidad con cualquier LLM OpenAI-compatible
- Optimizado para KoboldCpp
- Búsqueda web limitada exclusivamente a cmfchile.cl
- Funcionamiento completamente local excepto la búsqueda web opcional
- Arquitectura modular orientada a ampliaciones futuras

## Caso de uso

El agente está diseñado para responder preguntas relacionadas con:

- Corredores de seguros
- Normativa CMF
- Contratos de seguros
- Seguros de vida
- Intermediación de seguros
- Obligaciones regulatorias
- Conceptos de finanzas personales asociados al ámbito asegurador

Cuando la información se encuentra en la base documental local, la respuesta se genera exclusivamente desde el RAG.

Si la información disponible es insuficiente, el sistema puede realizar una búsqueda acotada al dominio oficial de la CMF para complementar la respuesta.

## Stack Tecnológico

| Componente | Tecnología |
|------------|------------|
| Orquestación | LangGraph |
| LLM | Qwen3VL-8B-Instruct |
| Servidor LLM | KoboldCpp |
| Embeddings | BAAI/bge-m3 |
| Vector Store | ChromaDB |
| Framework IA | LangChain |
| Recuperación | RAG |
| Búsqueda web | DuckDuckGo + filtro CMF |
| Lenguaje | Python 3.11+ |


## Arquitectura

(pendiente de subida)

## Roadmap simplificado
<img width="2720" height="1840" alt="estado_proyecto_agente_seguros" src="https://github.com/user-attachments/assets/61164d27-2693-4963-831e-cb9c89d4c750" />
