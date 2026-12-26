# Projeto_IA

## Requisitos
- Python3.12.10
- pandas 3.1.2
- numpy 2.5.5
- matplotlib 3.11.2
- scikit-learn 1.10.0
- ipykernel

## Organização dos ficheiros
```
projeto_triagem.ipynb
requirements.txt
README.md
dados/
    treino.csv
    validacao.csv
    teste.csv
    rotulos_teste.csv
```

## Como Arrancar e Executar

1. **Obter o projeto:** clonar o repositório no VS Code (`Git: Clone`) ou extrair o ZIP da entrega mantendo a pasta `dados/` na raiz do projeto.
2. **Instalar as bibliotecas** no terminal (trocar `python` por `python3` no macOS/Linux):
   ```bash
   python -m pip install -r requirements.txt
   ```
3. **Executar o notebook:** abrir `projeto_triagem.ipynb`, selecionar o kernel Python onde as bibliotecas foram instaladas e escolher **Restart → Run All**. Todos os caminhos de leitura são relativos (`dados/treino.csv`, `dados/validacao.csv`, `dados/teste.csv`).

Para escolher o kernel: **Select Kernel → Python Environments...** e escolher a opção marcada como **Global Env**. Se as bibliotecas foram instaladas num `venv`, escolher esse.

Para saber qual é o Python em uso:
```bash
python -c "import sys; print(sys.version.split()[0], '->', sys.executable)"
```

## Fluxo de Trabalho no Git (para o grupo)

Para evitar conflitos no `.ipynb`, evitem editar os três o mesmo ficheiro ao mesmo tempo na `main`:

1. Antes de começar: `git switch main` e `git pull origin main`.
2. Criar uma branch para a tarefa: `git switch -c nome-da-tarefa`.
3. Guardar e enviar: `git add .`, `git commit -m "O que foi feito"` e `git push -u origin nome-da-tarefa`, depois abrir **Pull Request** no GitHub para juntar à `main`.

--
clicares em Select Kernel → Python Environments..., escolhe a opção marcada como Global Env
## Este comando ajuda a saber qual é o Python Environments'
python -c "import sys; print(sys.version.split()[0], '->', sys.executable)"

## Conteudo do projeto:X são os dados de entrada (as pistas) e y é a resposta esperada (o alvo).
Treino → aprende padrões | Validação → escolhe e afina o melhor modelo

- **X (atributos / features):** tabela com as 10 colunas que descrevem o pedido no momento do registo (`equipamento`, `contexto`, `utilizadores_afetados`, `interrupcao_total`, `alternativa_disponivel`, `horas_desde_deteccao`, `reincidencias_30d`, `idade_anos`, `sinal_seguranca` e `periodo`). Usa-se X maiúsculo por convenção matemática, porque representa uma matriz com várias colunas.
- **y (variável-alvo / target):** uma única coluna com a resposta `urgente` (0 para não urgente, 1 para urgente). Usa-se y minúsculo porque representa um vetor de valores, um por cada linha de X.