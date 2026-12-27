# Triagem de pedidos de manutenção

## Requisitos
- Python 3.12.10
- pandas 3.1.2
- numpy 2.5.5
- matplotlib 3.11.2
- scikit-learn 1.10.0
- ipykernel 7.4.0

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

## Como arrancar e executar

1. **Obter o projeto:** clonar o repositório no VS Code (`Git: Clone`) ou extrair o ZIP da entrega, mantendo a pasta `dados/` na raiz do projeto.
2. **Instalar as bibliotecas** no terminal (trocar `python` por `python3` no macOS/Linux):
   ```bash
   python -m pip install -r requirements.txt
   ```
3. **Executar o notebook:** abrir `projeto_triagem.ipynb`, selecionar o kernel onde as bibliotecas foram instaladas e escolher **Restart → Run All**. Os caminhos de leitura são relativos.

---

## Só para o grupo

### Escolher o kernel
**Select Kernel → Python Environments...** e escolher a opção **Global Env**. Se as bibliotecas foram instaladas num `venv`, escolher esse.

Para saber qual é o Python em uso:
```bash
python -c "import sys; print(sys.version.split()[0], '->', sys.executable)"
```

### Fluxo de trabalho no Git
Evitem editar os três o mesmo `.ipynb` ao mesmo tempo.

1. Antes de começar: `git switch main` e `git pull origin main`.
2. Criar uma branch: `git switch -c nome-da-tarefa`.
3. Enviar: `git add .`, `git commit -m "O que foi feito"` e `git push -u origin nome-da-tarefa`.
4. Abrir um **Pull Request** no GitHub para juntar à `main`.

### Conceitos
Treino → aprende padrões. Validação → escolhe o melhor modelo.

- **X (atributos):** as 10 colunas que descrevem o pedido no registo (`equipamento`, `contexto`, `utilizadores_afetados`, `interrupcao_total`, `alternativa_disponivel`, `horas_desde_deteccao`, `reincidencias_30d`, `idade_anos`, `sinal_seguranca` e `periodo`). É maiúsculo por convenção, por ser uma matriz.
- **y (alvo):** a coluna `urgente` (0 não urgente, 1 urgente). É minúsculo por ser um vetor.