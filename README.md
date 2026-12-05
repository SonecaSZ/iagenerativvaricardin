# Ricardin Inteligente

Chatbot com IA generativa que responde perguntas em português usando a Wikipedia como fonte de contexto, em uma arquitetura simples de **RAG** (Retrieval-Augmented Generation): primeiro recupera um trecho relevante, depois gera a resposta com base nele.

**Demo:** [LINK DO SEU SPACE NO HUGGING FACE]

## O que ele faz

- Recebe uma pergunta em linguagem natural
- Busca automaticamente um trecho na Wikipedia em português
- Gera a resposta com um LLM da Hugging Face, usando o trecho como contexto
- Oferece uma interface web simples feita com Gradio

## Como funciona

```text
Pergunta → Busca na Wikipedia (até 1000 caracteres) → Prompt com contexto + pergunta → LLM (API Hugging Face) → Resposta
```

1. O usuário envia uma pergunta.
2. O app busca na Wikipedia (biblioteca `wikipedia`) e recorta até 1000 caracteres do conteúdo.
3. O trecho e a pergunta são combinados em um prompt.
4. O modelo gera a resposta via API de inferência da Hugging Face.
5. O Gradio exibe o resultado.

## Exemplo

> **Pergunta:** Quem descobriu o Brasil?
> **Resposta:** Pedro Álvares Cabral chegou ao Brasil em 1500.

## Tecnologias

- Python
- [Gradio](https://gradio.app/) para a interface
- [wikipedia](https://pypi.org/project/wikipedia/) para a recuperação de contexto
- API de inferência da [Hugging Face](https://huggingface.co/docs) para gerar as respostas
- Modelo padrão: `mistralai/Mistral-7B-Instruct-v0.1` (pode ser trocado por outro modelo de texto)

## Como rodar

### Online (Hugging Face Spaces)

1. Crie um Space do tipo **Gradio** e envie os arquivos do projeto.
2. Em **Settings → Variables and secrets**, adicione o secret:

| Nome | Valor |
|---|---|
| `HF_TOKEN` | seu token de acesso da Hugging Face |

3. O Space reinicia e o app fica disponível.

### Localmente

```bash
git clone https://github.com/SonecaSZ/[NOME-DO-REPO].git
cd [NOME-DO-REPO]
pip install -r requirements.txt
export HF_TOKEN=seu_token_aqui   # Windows (PowerShell): $env:HF_TOKEN="seu_token_aqui"
python app.py
```

Nunca coloque o token direto no código nem envie ele ao repositório.

## Estrutura

```text
├── app.py              # Aplicação: busca, prompt, chamada ao modelo e interface
└── requirements.txt    # Dependências
```

## Limitações

- A recuperação usa só um trecho curto (1000 caracteres) de uma busca na Wikipedia, então respostas que dependem de outras partes do artigo podem sair incompletas.
- Não há citação da fonte nem verificação da resposta, e o modelo ainda pode errar ou inventar informações.
- A busca pode retornar um artigo diferente do esperado quando o termo é ambíguo.
- A disponibilidade e os limites da API de inferência gratuita da Hugging Face podem mudar.

## Próximos passos

- [ ] Exibir o link da página da Wikipedia usada como fonte
- [ ] Buscar mais de um trecho e escolher os mais relevantes (embeddings e banco vetorial)
- [ ] Guardar o histórico da conversa
- [ ] Testar modelos mais recentes
- [ ] Avaliar a qualidade das respostas com um conjunto de perguntas de teste

## Autor

Raul Ferreira de Aguiar Junior · [LinkedIn](www.linkedin.com/in/raul-ferreiraa)
