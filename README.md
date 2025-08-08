# <center> Análise de Tendências de Setores com CrewAI

Este projeto utiliza a biblioteca **CrewAI** para criar e coordenar agentes de inteligência artificial especializados na coleta e análise de dados de um determinado setor, identificando tendências, oportunidades e riscos de mercado. Projeto desenvolvido para finalidade de estudos.

## <center> Funcionalidades

- **Coleta de dados**: Agente especializado em buscar e organizar informações sobre o setor definido.
- **Análise de tendências**: Agente que identifica padrões e oportunidades relevantes nos dados coletados.
- **Orquestração de agentes**: Coordenação entre agentes usando **CrewAI** e **Tasks** para fluxo de trabalho automatizado.
- **Customização por setor**: Possibilidade de definir o setor de interesse através de parâmetros.

## <center> Tecnologias Utilizadas

- [Python](https://www.python.org/)
- [CrewAI](https://github.com/joaomdmoura/crewai)
- [python-dotenv](https://pypi.org/project/python-dotenv/)
- [Jupyter Notebook](https://jupyter.org/)

## <center> Como Executar

1. **Clone este repositório**
   ```bash
   git url
   cd repositorio
   ```

2. **Crie um ambiente virtual e ative**
   ```bash
   py -3.12 venv path/name-env
   source name-env/bin/activate   # Linux/Mac
   name-env\Scripts\activate      # Windows
   ```

3. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure as variáveis de ambiente**  
   Crie um arquivo **.env** com as chaves necessárias, por exemplo:
   ```env
   OPENAI_API_KEY=your_key_here
   ```

5. **Execute o notebook**
   ```bash
   jupyter notebook analise.ipynb
   ```

## <center> Exemplo de Uso

No notebook, é possível definir o **setor** desejado e executar o pipeline para:
- Buscar informações sobre o setor
- Processar e analisar tendências
- Obter um relatório final

```python
setor = "tecnologia"
crew.run(inputs={"setor": setor})
```

