# Git

## Squash (Esmagar)

### 3 commits :

1. Create database table
2. Correct a typo in the table
3. Add an interface button

O Squash junta e destrói. Ele pega nos 3 commits e esmaga-os num único commit.

Na main entra apenas 1 commit consolidado, "Added a Tabele and a Button".

## Rebase (Mudar a Base)

Organiza e reordena. Ele não destrói os commits. Os 3 commits continuam a existir separadamente. O que o Rebase faz é apenad mudar a base/ponto de partida da minha feature-branch.

Outras pessoas enviaram trabalho para a main enquanto eu desenvolvia, a minha branch ficou desatualizada. 

No Rebase os meus 3 commits são retirados da minha branch, existe um Pull/Fetch do que está na main, atualiza a minha branch, e só depois colam os meus 3 commits um a um no topo do trabalho deles.

# Tipos de Merge

Tanto no Git puro como nas opções visuais do Azure DevOps, existem 4 tipos principais de Merge :

1. Basic Merge
2. Squash Merge
3. Rebase and Fast-Forward
4. Outro que não me lembro

## Azure DevOps

É possível ir às definições do repositório de Azure DevOps e bloquear os tipos de merge que a equipa não deve usar.

## Azure DevOps e Rebase Fast-forward

O Rebase and Fast-Forward faz o mesmo que o Rebase :

- Mantem-se todos os commits individuais
- O histórico fica linear, sem ramificações, e mantém o detalhe de cada commit
- O problema é que se houver conflitos, eles tem de ser resolvidos commit a commit (porque não houve um Squash)

### O Cenário Sem Squash 
### (Rebase Fast-forward)

3 commits :

1. C1 - Create database table
2. C2 - Correct a typo in the table
3. C3 - Add an interface button


3 commits na feature-branch (C1, C2 e C3)

Quando fazemos o rebase (a inserção), o Git tenta inserir is commits e resolver os conflitos 1 de cada vez :

- Pega no C1 e tenta aplicá-lo no topo da main. Houve conflito? Se sim, gera o conflito e o dev resolve.

- Pega no C2 e tenta aplicá-lo. Se o C2 mexer nas mesmas linhas que originaram o conflito anterior, temos de resolver outro conflito.

- Pega no C3 e repete o processo.

Ou seja, ás vezes acabamos por resolver conflitos no mesmo ficheiro 3 vezes seguidas.

### Cenário com Squash

Quando o Git vai aplicar as alterações da minha feature-branch no topo da main, ele só tem de aplicar 1 comit (1 commit único que contém 3 commits esmagados)

# Conclusão

Com Squash seria mais prático, mas não teria a individualidade dos commits

