<a href="https://mikeshiryu.github.io/suporte-kanban-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="Kanban de Suporte. Chamado parado aparece para todo mundo"></a>

# Kanban de Suporte

Um quadro que o time inteiro vê mudar ao vivo, com alerta de chamado sem resposta, menção nos comentários e a premiação da semana calculada ali mesmo.

**[Abrir a demonstração](https://mikeshiryu.github.io/suporte-kanban-showcase/demo/)** | [A história no site](https://mikeshiryu.github.io/projetos/kanban-de-suporte/)

Sistema do chatPro, onde trabalho. O código é da empresa e fica fechado. A demonstração usa dados fictícios.

<a href="https://mikeshiryu.github.io/suporte-kanban-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: Kanban de Suporte, com dados fictícios"></a>

## O caminho de um chamado

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-kanban-de-suporte-celular.svg">
    <img src="./assets/readme/fluxo-kanban-de-suporte.svg" width="100%" alt="Caminho do dado em Kanban de Suporte. 1, Chamado: chega do CRM ou de uma pessoa. 2, Porteiro: um cartão por chamado, mesmo se repetir. 3, Quadro: todos veem a mudança ao vivo. 4, 12 horas: parou? entra no contador do topo. 5, Semana: a premiação sai calculada.">
  </picture>
</p>

## Decisões técnicas

| Escolhi | Em vez de | Porque |
|---|---|---|
| Um registro único por setor e número externo | Procurar antes de gravar | Dois envios ao mesmo tempo continuam dando um cartão só |
| Limite de coluna que avisa | Limite que bloqueia | Quem conhece a urgência é o time |
| Cálculo da premiação separado da tela | Conta dentro do componente | Dá para testar a regra sozinha e reaproveitar |
| Mostrar o que ficou de fora e o motivo | Mostrar só o total | A pessoa confere a própria premiação sem perguntar |
| Buscar os dados em sequência, com pausa e nova tentativa | Disparar tudo de uma vez | A outra plataforma tem limite de consultas |

## Um pedaço por dentro

Na premiação, cada atendimento sai com a resposta pronta: contou ou ficou de fora, e por quê.

```ts
type Atendimento = { id: string; pessoa: string; motivo: string };
type Conferido = Atendimento & { conta: boolean; porque: string };

export function confere(lista: Atendimento[], motivos: Set<string>): Conferido[] {
  const vistos = new Set<string>();
  return lista.map((a) => {
    const repetido = vistos.has(a.id);
    vistos.add(a.id);
    if (repetido) return { ...a, conta: false, porque: "repetido na planilha" };
    if (!motivos.has(a.motivo)) return { ...a, conta: false, porque: "motivo fora da regra" };
    return { ...a, conta: true, porque: "dentro da regra" };
  });
}
```

Exemplo escrito para este README. O código do sistema é fechado.

## Do que é feito

| Peça | Onde entra |
|---|---|
| React, TypeScript e Tailwind | Quadro, cronograma e painel |
| Supabase | Login, dados, arquivos e tempo real |
| Edge Functions | Porta de entrada dos chamados do CRM |
| Zod | Confere cada planilha antes do cálculo |
| Vitest e GitHub Actions | Testes e verificação a cada envio |

<details>
<summary><b>Ver as telas</b></summary>
<br>

| <img src="./assets/readme/tela-quadro.png" width="100%" alt="Cinco colunas e o alerta de quem espera"> | <img src="./assets/readme/tela-chamado.png" width="100%" alt="Checklist, conversa e histórico no mesmo chamado"> |
|---|---|
| Cinco colunas e o alerta de quem espera | Checklist, conversa e histórico no mesmo chamado |

| <img src="./assets/readme/tela-comissionamento.png" width="100%" alt="A premiação da semana, pessoa por pessoa"> | <img src="./assets/readme/tela-cronograma.png" width="100%" alt="O prazo de cada chamado, por responsável"> |
|---|---|
| A premiação da semana, pessoa por pessoa | O prazo de cada chamado, por responsável |

<img src="./assets/readme/tela-painel.png" width="100%" alt="Carga por pessoa e idade dos chamados">

Carga por pessoa e idade dos chamados

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
