# Como contribuir

Este guia vale quando o projeto não tem um `CONTRIBUTING.md` próprio. As regras de acesso
e revisão do repositório de destino prevalecem.

1. Leia o README e, se houver, o `AGENTS.md` do projeto. Identifique a mudança esperada e como testá-la.
2. Parta da `main` atualizada. Faça uma mudança por vez e rode as verificações locais do projeto.
3. Use uma mensagem de commit que descreva o resultado, por exemplo `fix(busca): preservar o filtro ao voltar`.

## Como entregar

- **Com revisão obrigatória:** use uma branch curta, como `fix/filtro`, e abra um pull request.
  Explique o motivo, o que mudou e como verificou. Aguarde as aprovações e os checks exigidos.
- **Com envio direto autorizado:** depois dos testes locais, envie à `main` sem reescrever o histórico.
  Se houver conflito ou dúvida sobre a autorização, use um pull request.

## Como abrir uma tarefa

Informe o objetivo, o critério de aceite e como reproduzir ou testar. Em repositórios públicos,
use apenas exemplos sintéticos. Não inclua credenciais, dados pessoais, arquivos de estado nem
conteúdo privado em commits, issues, comentários ou capturas de tela.

Para problemas de segurança, siga a [política de comunicação privada](SECURITY.md).
