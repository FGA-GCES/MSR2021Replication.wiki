Wiki responsável pela documentação das sprints dos grupos da matéria [Gerência de Configuração e Evolução de Software](https://github.com/FGA-GCES/A-disciplina), da UnB/FGA.

- [Semestre 2023/1](https://github.com/FGA-GCES/rasa/wiki/Resumo-2023-1)

# Modelos de documento para Sprint e projeto

Para a documentação das sprints durante a matéria podem ser usados os seguintes modelos:
- [Modelo de documentação para sprint](Modelo-documento-de-sprint)
- [Modelo de resumo das sprints](Modelo-resumo-das-sprints)

# Padrões de branch e commit

Para uma melhor organização do repositório é sugerido que a criação de _branchs_ e _commits_ sigam os seguintes padrões:

## Branches

O nome da branch deve seguir o padrão snake-case e ser abstraído do nome da _issue_ de usuário a qual se refere, precedido pelo ID da mesma.

**Exemplo:**

```
1_create_development_environment
```

## Commits

Já os _commits_ devem ser finalizados pelo ID da _issue_ ao qual se referem, precedido pelo texto desejado e um hífen. Os verbos devem ser conjugados no infinitivo.

**Exemplo:**
```
Create docker file - 1
```

> Reforçando que esses padrões são sugestões para o decorrer dos semestres, sendo passíveis de alteração