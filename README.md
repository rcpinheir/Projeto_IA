# Projeto_IA

## Como Arrancar e Executar

1. **Obter o projeto:** clonar o repositório no VS Code (`Git: Clone`) ou extrair o ZIP da entrega mantendo a pasta `dados/` na raiz do projeto.
2. **Instalar as bibliotecas** no terminal (trocar `python` por `python3` no macOS/Linux):
   ```bash
   python -m pip install pandas numpy matplotlib scikit-learn ipykernel
   ```
3. **Executar o notebook:** abrir `projeto_triagem.ipynb`, selecionar o kernel Python onde as bibliotecas foram instaladas e escolher **Restart → Run All**. Todos os caminhos de leitura são relativos (`dados/treino.csv`, `dados/validacao.csv`, `dados/teste.csv`).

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

X (atributos / features): é uma tabela com as 10 colunas que descrevem o pedido no momento do registo (equipamento, contexto, utilizadores_afetados, interrupcao_total, alternativa_disponivel, horas_desde_deteccao, reincidencias_30d, idade_anos, sinal_seguranca e periodo). Usa-se X maiúsculo por convenção matemática, porque representa uma matriz/tabela com várias colunas.

y (variável-alvo / target): é uma única coluna com a resposta urgente (0 para não urgente ou 1 para urgente). Usa-se habitualmente y minúsculo porque representa apenas uma lista/vetor de valores, um por cada linha de X
