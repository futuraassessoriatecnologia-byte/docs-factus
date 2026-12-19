# Conversão de Unidades na NF de Fornecedor

O fornecedor vende em uma unidade (ex.: **MIL**) e você controla o estoque em outra (ex.: **UN**). A conversão de unidades faz o sistema transformar uma na outra sozinho quando você importa o XML da nota. O estoque entra na unidade do produto e o custo unitário já sai correto.

Você cadastra a conversão **uma vez** e ela vale para todas as notas futuras com aquela unidade.

---

## Exemplo rápido

Nota do fornecedor: **2 MIL** de etiqueta a **R$ 50,00** cada MIL. No seu cadastro, a etiqueta é controlada em **UN**. Conversão cadastrada: 1 MIL = 1000 UN.

| Item | Valor |
|------|-------|
| Quantidade e valor na nota | 2 MIL a R$ 50,00 (os mesmos do XML) |
| Estoque após o encerramento | 2.000 UN |
| Custo unitário | R$ 0,05 por UN |

---

## 1. Cadastrar a conversão na Unidade de Medida

### Como acessar

**Produtos → Cadastros → Unidade de Medida**

![Lista de unidades de medida com a unidade MIL e a coluna Conversão mostrando 1000 UN](img1.png)

*Lista de unidades: a coluna **Conversão** mostra que a unidade MIL já tem a conversão para 1000 UN.*

### Passo a passo

1. Localize a unidade de compra (ex.: **MIL**) e abra o cadastro dela. Se for nova, grave a unidade antes.
2. No bloco **Conversão para a unidade do produto (importação de NF de fornecedor)**, informe o texto "1 unidade = [fator] [unidade do produto]". Exemplo: 1 MIL = **1000** UN.
3. Clique em **Adicionar**.

![Cadastro da unidade MIL com o bloco de conversão e a conversão 1 MIL = 1000 UN na lista](img2.png)

*Cadastro da unidade MIL em edição: a conversão **1 MIL = 1000 UN** já aparece na lista do bloco. Para incluir outra, informe o fator, escolha a unidade e clique em **Adicionar**.*

| Ação | O que acontece |
|------|----------------|
| **Adicionar** para uma unidade nova | Cria a conversão |
| **Adicionar** de novo para a mesma unidade de destino | Troca o fator antigo pelo novo |
| **Remover** | Pede confirmação e apaga a conversão |

A grade de unidades mostra a coluna **Conversão** com tudo o que já existe, como "1000 UN, 12 CX".

!!! info "Unidade ainda não gravada"
    O bloco de conversão fica desabilitado enquanto a unidade não foi gravada. Grave primeiro.

!!! warning "Atenção"
    Excluir uma unidade apaga também as conversões dela.

!!! note "A conversão vale em uma direção só"
    Se você cadastrou 1 MIL = 1000 UN, o sistema **não** cria sozinho 1 UN = 0,001 MIL. A conversão também é igual para todos os produtos e fornecedores: não existe fator específico por produto.

---

## 2. Usar na importação do XML

### Como acessar

**Entradas → Documento de Entrada (NF-e/CT-e/NFS-e) → Importar NF-e/CT-e/NFS-e**

Na tela em que você localiza ou cadastra os produtos da nota, observe a coluna **Conversão (duplo clique)**, ao lado de **U.M.**

!!! note "Sobre as próximas imagens"
    Para mostrar os avisos, a conversão de MIL para UN foi **removida** antes de importar a nota. Por isso as imagens abaixo mostram o item sem conversão. Com a conversão cadastrada (como na seção 1), a coluna mostraria **1 MIL = 1000 UN** e o item não ficaria laranja.

![Tela de importação do XML com a coluna Conversão mostrando Sem conversão MIL -> UN](img3.png)

*Importação do XML: o produto já está associado, a nota veio em **MIL** e o produto usa **UN**. Sem a conversão cadastrada, a coluna mostra **Sem conversão MIL -> UN**. Um duplo clique nela permite cadastrar a conversão na hora.*

| O que aparece | Significado |
|---------------|-------------|
| **1 MIL = 1000 UN** | Conversão cadastrada. Será aplicada |
| **Sem conversão MIL -> UN** | A unidade da nota é diferente da do produto e não há conversão cadastrada |
| **Mesma unidade** | Nada a converter |
| Vazio | O item ainda não tem produto vinculado |

### Cadastrar a conversão sem sair da importação

1. Dê **duplo clique** na coluna **Conversão** do item (ou clique com o botão direito e escolha **Cadastrar conversão da unidade**).
2. O sistema pergunta "1 MIL equivale a quantos UN?". Informe o fator. Aceita `1.000` (mil) e `0,5` (meio).
3. Confirme. A conversão é gravada e a coluna se atualiza.

Se a unidade da nota ainda não existir no cadastro, o sistema cadastra para você.

!!! warning "Avisos que você pode receber"
    - **Item sem produto:** vincule ou cadastre o produto antes.
    - **Mesma unidade:** não há o que converter.
    - **Fator 0 ou cancelar:** nada é gravado.

### Importar os itens

Clique em **Importar itens**. Para cada item, o sistema:

- Cadastra automaticamente qualquer unidade do XML que não exista (a sigla recebe o mesmo texto da descrição) e avisa você.
- Preenche **Qtd. por embalagem** com o fator da conversão.
- Mantém a quantidade e o valor exatamente como estão no XML.

---

## 3. Item lançado à mão

Se você lança o item manualmente, ao escolher a **Unid. Compra** o sistema aplica o fator da conversão. Se não houver conversão, a **Qtd. por embalagem** volta para 1.

!!! note "Trocar o produto depois"
    Se você trocar o produto do item depois de escolher a unidade, o fator **não** é recalculado. Escolha a unidade de novo.

---

## 4. Conferir na grade de itens da nota

Item com unidade diferente da do produto e **Qtd. por embalagem** igual a 1 aparece em **laranja**. Isso indica que a conversão provavelmente está faltando. Há uma legenda embaixo da grade.

![Grade de itens da NF com o item em laranja, unidade UN, unidade de compra MIL, embalagem 1 e a legenda embaixo](img4.png)

*Item importado sem conversão: o produto usa **UN**, a unidade de compra é **MIL** e a **Qtd. por embalagem** ficou **1**. A linha fica laranja e a legenda aparece embaixo da grade. Neste exemplo, encerrar assim daria entrada de **0,18 UN** no estoque, em vez de **180 UN**. Com a conversão de 1000, a embalagem viria 1000 e o custo unitário seria R$ 1.615,54 ÷ 1000 = **R$ 1,62**.*

Clique com o botão direito no item para abrir:

- **Abrir cadastro da unidade de compra**
- **Abrir cadastro da unidade do produto**

Corrija a conversão ou a **Qtd. por embalagem** do item.

---

## 5. Encerrar a nota

Ao encerrar, se ainda houver item laranja, o sistema lista os itens ("nota: MIL, produto: UN") e pergunta se deseja continuar. A opção marcada é **Não**.

- Responda **Não** para voltar e corrigir.
- Responda **Sim** se a diferença for intencional. O estoque entra sem conversão.

No encerramento, o estoque recebe **quantidade × Qtd. por embalagem** e o custo unitário é dividido pela embalagem.

!!! info "Quando o sistema não avisa"
    Unidades iguais (mesma sigla) nunca geram aviso.

!!! info "CT-e e NFS-e"
    CT-e e NFS-e não movimentam estoque, então não mostram nenhum aviso de unidade: nem linha laranja, nem legenda, nem "Sem conversão" na importação, nem a pergunta no encerramento. Se existir conversão cadastrada, ela é aplicada normalmente.

---

## Perguntas frequentes

**Cadastrei 1 MIL = 1000 UN. Posso receber em UN e converter para MIL?**
Não. A conversão só vale na direção cadastrada. Para a direção oposta, cadastre outra conversão (1 UN = 0,001 MIL).

**Meu fornecedor usa MIL para um produto e DZ para outro. Funciona?**
Sim. Cadastre uma conversão para cada unidade de compra.

**O mesmo MIL precisa de fator diferente em cada produto. Dá para fazer?**
Não. O fator é por unidade, igual para todos os produtos. Nesse caso, ajuste a **Qtd. por embalagem** do item na nota.

**Mudei o fator. As notas antigas mudam?**
Não. O novo fator vale a partir da próxima importação.

**Digitei o fator errado.**
Na tela **Unidade de Medida**, use **Adicionar** novamente para a mesma unidade e informe o fator correto.

**A quantidade da nota mudou para 2.000?**
Não. A nota mantém quantidade e valor do XML. A conversão só aparece no estoque e no custo.

---

<!--
??? note "Referência técnica"

    Card 149 (Azure DevOps). Scripts SQL 723-725.
    Tabela: UNIDADE_CONVERSAO (UNI_CODIGO_ORIGEM, UNI_CODIGO_DESTINO, UNC_FATOR)
    Fontes: fontes/Funcoes/uUnidadeConversao.pas, tela Unidade de Medida, uNotaFiscalFornecedor.pas, uEncerrarNFFornecedor.pas
    Campo do item: INFF_QTD_EMBALAGEM
    Skill: factus-nfe (seção "Conversão de unidade na importação da NF de Fornecedor")
-->
