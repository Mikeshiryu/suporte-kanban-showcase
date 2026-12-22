<a href="https://mikeshiryu.github.io/suporte-kanban-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="Kanban de Suporte. O quadro avisa quando um chamado fica para trás"></a>

# Kanban de Suporte

O time inteiro vê o quadro mudar na hora. Se um chamado passa de 12 horas sem ninguém mexer, ele aparece em um contador lá em cima. A premiação da semana também é calculada ali.

**[Abrir a demonstração](https://mikeshiryu.github.io/suporte-kanban-showcase/demo/)** | [Ler sobre ele no site](https://mikeshiryu.github.io/projetos/kanban-de-suporte/)

Fiz este sistema no chatPro, onde eu trabalho. O código é da empresa e fica fechado, então aqui você encontra a demonstração, com dados inventados.

<a href="https://mikeshiryu.github.io/suporte-kanban-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: Kanban de Suporte, com dados fictícios"></a>

## O caminho de um chamado

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-kanban-de-suporte-celular.svg">
    <img src="./assets/readme/fluxo-kanban-de-suporte.svg" width="100%" alt="Caminho do dado em Kanban de Suporte. 1, Chamado: chega do CRM ou de uma pessoa. 2, Porteiro: um cartão por chamado, mesmo se repetir. 3, Quadro: todos veem a mudança ao vivo. 4, 12 horas: parou? entra no contador do topo. 5, Semana: a premiação sai calculada.">
  </picture>
</p>

## Por que ele funciona desse jeito

Cada chamado tem um registro único, formado pelo setor e pelo número que vem de fora. Se eu procurasse antes de gravar, dois envios no mesmo instante ainda poderiam virar dois cartões.

O limite da coluna avisa, mas deixa passar. Acho que quem está atendendo sabe melhor do que o sistema o que é urgente.

O cálculo da premiação eu tirei de dentro da tela, para poder testar a regra sem abrir nada. Também fiz questão de mostrar o que ficou de fora e o motivo, porque só o total não responde a dúvida de ninguém.

A outra plataforma limita a quantidade de consultas. Por isso o sistema busca os dados aos poucos, com uma pausa no meio, e tenta de novo quando falha.

## Um pedaço do código

Este trecho decide se um atendimento conta para a premiação. Ele sempre devolve o motivo junto.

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

Escrevi este exemplo só para o README, já que o código do sistema é fechado.

## O que eu usei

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

| <img src="./assets/readme/tela-quadro.png" width="100%" alt="O quadro, com o aviso de quem está esperando"> | <img src="./assets/readme/tela-chamado.png" width="100%" alt="Um chamado aberto, com a conversa e o checklist"> |
|---|---|
| O quadro, com o aviso de quem está esperando | Um chamado aberto, com a conversa e o checklist |

| <img src="./assets/readme/tela-comissionamento.png" width="100%" alt="A premiação da semana, pessoa por pessoa"> | <img src="./assets/readme/tela-cronograma.png" width="100%" alt="Os prazos de cada um"> |
|---|---|
| A premiação da semana, pessoa por pessoa | Os prazos de cada um |

<img src="./assets/readme/tela-painel.png" width="100%" alt="Quem está com mais chamados, e há quanto tempo">

Quem está com mais chamados, e há quanto tempo

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
