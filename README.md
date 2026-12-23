# ✉️ Gerador de cartinhas

Escreva uma cartinha de ano novo que só abre na virada do ano.

**[Criar minha cartinha](https://luc-moreira.github.io/GeradorDeCartinhas/)**

## Como usar

1. Escreva para quem é, de quem é (opcional) e a carta.
2. Escolha o fuso horário da virada e a cor do envelope.
3. Confira a prévia, baixe o arquivo e envie para a pessoa.

## Como funciona

A cartinha gerada é criptografada com uma chave que só é publicada na virada do ano (na prática, poucos segundos antes da meia-noite do fuso escolhido). Depois de gerada, é praticamente impossível lê-la antes da hora, mesmo mexendo no relógio do computador.

Tudo é executado localmente, no seu navegador. Ninguém tem acesso às suas cartinhas, a não ser que você as mande. Nem mesmo o criador da ferramenta pode lê-las.

### Para ser sincero

- A chave vem da [drand](https://drand.love), uma rede pública mantida por várias organizações independentes. O "praticamente impossível" depende de elas não se juntarem para burlar o sistema e de a criptografia usada não ser quebrada.
- Para abrir a cartinha é preciso ter internet. Se a drand deixar de existir, a carta não poderá ser aberta, então guarde uma cópia do texto se ele for importante.
- Só o texto da carta é criptografado. Os nomes de quem envia e de quem recebe, a data de abertura e a cor não são.
- Depois da virada, qualquer pessoa com o arquivo consegue ler a carta.

## Licença

Desenvolvido por LucMoreira e licenciado sob a [licença MIT](LICENSE). As bibliotecas incluídas, como a [tlock-js](https://github.com/drand/tlock-js), mantêm suas próprias licenças.
