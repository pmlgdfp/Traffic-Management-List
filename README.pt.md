# Traffic Management List

Sequência das chegadas, com hora e espera.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Traffic-Management-List-Manual-PT.pdf)

![Traffic Management List](images/traffic-management-list.png)

## Instalar e usar, em resumo

1. Descarrega [`Traffic-Management-List-Setup.exe`](download/Traffic-Management-List-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Traffic-Management-List.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. A janela aparece no radar. Escreve `.LFRTML` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

## Introdução

### O que é

A **Traffic Management List** põe as chegadas pela hora a que passam no ponto de referência.

### Para que serve

- Ver a ordem das chegadas.
- Saber quem precisa de esperar.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Traffic-Management-List-Setup.exe`](download/Traffic-Management-List-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Traffic-Management-List.zip`](download/Traffic-Management-List.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Traffic-Management-List.dll`](download/Traffic-Management-List.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Traffic-Management-List-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Traffic-Management-List.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Traffic-Management-List.dll**.
3. Clica em **Traffic Management List** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Traffic-Management-List.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Traffic Management List**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

## A janela

### A Traffic Management List

![A Traffic Management List](images/traffic-management-list-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Barra de título: arrasta-a para mudar a janela de sítio. O quadrado da direita fecha. |
| **2** | Menus da lista: ver o capítulo seguinte. |
| **3** | Cabeçalho das colunas. |
| **4** | Um voo por linha. As cores estão na tabela. |
| **5** | Barra para andar na lista. A roda do rato também anda. |

### As colunas

| Nome | Significado |
|---|---|
| **C/S** | Indicativo. |
| **AFL** | Nível atual. |
| **ATYP / W** | Tipo e esteira. |
| **ETO** | Hora prevista no ponto. |
| **EAT** | Hora prevista de aproximação, se estiver em espera. |
| **STAR / ARWY** | Chegada e pista. |
| **HOLD** | Clica para o pôr em espera. |

### As cores

| Cor | Significado |
|---|---|
| Branco | O voo é teu. |
| Verde claro | Está coordenado contigo. |
| Verde escuro | Está só avisado. |
| STAR e pista a verde vivo | Ainda ninguém as deu. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRTML` e carrega em <kbd>Enter</kbd>. A lista aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

### Mexer na lista

1. **View** escolhe se o cabeçalho aparece e que colunas se veem. **Default** volta ao início.
2. **Font** muda o tamanho da letra: **Small**, **Medium** ou **Large**.
3. A palavra a seguir é a ordem. Clica nela para escolher outra.
4. **Reduced** mostra a lista curta.
5. Uma palavra a azul quer dizer que o filtro ou a ordem não é o normal.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRTML` | Abre ou fecha a lista. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Traffic-Management-List/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Traffic-Management-List
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
