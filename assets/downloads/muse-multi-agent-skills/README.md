# Skills para orquestrar ChatGPT, Claude e Gemini a partir do Muse

Estas são as skills que uso para o Muse (meu agente pessoal) operar outras
ferramentas de IA pelo navegador, em vez de tentar fazer tudo sozinho:

- `chatgpt_web/` — segunda opinião, rascunhos, pesquisa e revisão no ChatGPT
- `claude_web/` — texto longo, ideias criativas e análise no Claude
- `gemini_image_generation/` — imagens com o Gemini Nano Banana, incluindo o
  truque de recuperar o arquivo pelo link de compartilhamento
  (share link -> Expand image -> URL direta lh3 -> baixar na hora),
  porque o botão de download dentro do Gemini nem sempre entrega o arquivo
  quando um agente está operando o navegador

Cada pasta tem um `skill.yaml` (nome/descrição) e um `SKILL.md` (o passo a
passo que o agente lê antes de executar).

São versões públicas e limpas das minhas skills pessoais: sem e-mail, sem
nome de conta e sem links de projetos privados. Adapte para as suas contas
antes de usar, e nunca cole senha, código de verificação ou dado privado
nessas ferramentas.

Post que explica o esquema: https://vczb.github.io/ia/2026/12/27/usando_uma_ia_para_controlar_outras_ias.html
