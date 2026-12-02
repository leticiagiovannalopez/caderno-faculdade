# 📚 Caderno da Faculdade

**Tudo o que aprendemos no 1º ano de Engenharia de Software, num só lugar, com a IA como professora particular.**

🔗 **Acesse:** [caderno-yoyo.vercel.app](https://caderno-yoyo.vercel.app)

---

## Sobre

Começou como um material só para mim, para revisar o ano. Como já trabalho na área e consegui pegar um pouquinho de experiência, aproveitei para juntar também algumas dicas do mercado de tecnologia e compartilhar com a minha turma.

O objetivo não é entregar respostas prontas, e sim ajudar cada pessoa a **aprender de verdade**, usando a IA para estudar e não para copiar.

## O que tem no caderno

### 🎓 Matérias
As 8 disciplinas do ano, separadas por semestre. Cada uma traz:
- o que a matéria ensina e os temas principais;
- de 4 a 6 conceitos explicados de forma direta;
- onde aquilo aparece no mercado de trabalho;
- **um prompt pronto para transformar a IA em professora daquela matéria**: ela pergunta se você quer um resumo, uma explicação completa ou algo aprofundado, ensina um tema por vez, passa exercícios, corrige e pode até preparar um vídeo de 1 minuto no NotebookLM.

| 1º semestre | 2º semestre |
|---|---|
| Interface e Jornada do Usuário | Design Profissional |
| Engenharia de Prompt e Aplicações em IA | Front-End para Web |
| Prototipagem de Sistemas Computacionais | Algoritmos e Pensamento Computacional |
| Programação de Computadores | Modelagem de Banco de Dados |

### 💼 Carreira
- Dicas de quem já trabalha na área (projetos pessoais, AWS, IA como professora e mais).
- Prompt para otimizar o currículo para filtros ATS, partindo do seu currículo atual.
- As duas apresentações que eu usei de verdade (estágio e efetivação) e **a estratégia por trás de cada uma**.

### 🛠️ Projetos
Seis ideias de projetos de portfólio, cada uma com um prompt de mentoria que guia da arquitetura ao deploy: requisitos, stack, modelagem, segurança, testes e README.

## Como foi feito

- **HTML, CSS e JavaScript puros**, sem frameworks nem build.
- **100% responsivo**, com navegação inferior no celular.
- Tema claro e escuro automático, de acordo com o sistema.
- Abertura animada, guia interativo do caderno e transições animadas nas apresentações.
- Respeita `prefers-reduced-motion` para quem prefere menos animação.
- Hospedado na **Vercel**.
- Construído com a ajuda do **Claude** (Anthropic), usando a IA como parceira de desenvolvimento.

## Estrutura

```
├── index.html                       # o caderno
├── ap-leticia-estagio.html          # apresentação do estágio
├── ap-leticia-estagio-download.html # versão para baixar (imagens embutidas)
├── ap-leticia.html                  # apresentação da efetivação
├── img-*.webp                       # imagens da apresentação do estágio
├── Curriculo_LeticiaLopez.pdf       # currículo de exemplo
└── vercel.json
```

## Rodando localmente

Não precisa instalar nada. Basta abrir o `index.html` no navegador ou subir um servidor simples:

```bash
python -m http.server 8000
# acesse http://localhost:8000
```

## Contribua

Tem uma dica, um prompt melhor ou encontrou algum erro? Abra uma *issue* ou mande uma mensagem. 💬

---

Feito com carinho por **Yoyo** · [LinkedIn](https://www.linkedin.com/in/leticiagiovannalopez) · [GitHub](https://github.com/leticiagiovannalopez)
