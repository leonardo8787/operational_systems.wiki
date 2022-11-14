Na etapa 1 desta produção foi me dada dois arquivos de dados contendo números flutuantes e nomes, peparados por vígulas. O primeiro foco foi pegar essas tabelas de dados e tokenizar as linhas a fim de tirar os números limpos, para que pudesse analizar a quantidade de aparições de cada elemento. Para isso criei uma tabela Hash, a qual continha um número como chave e os seus valores eram as quantidades de aparições na tabela de dados. A classe desses números seria o nome de flor atribuído a cada linha.

A tabela Hash que recebe esses valores é a denominada "texto", a qual utilizei a seguinte função para preenchela:

~~~
void ler()
{
    auto start = std::chrono::steady_clock::now();
    ifstream file1;
    file1.open("src/dataset/D.csv");

    string palavra;
    string key;
    char *output;
    char *token;
    int coluna = 1;
    int linha = 1;
    string linhaStr;

    vector<string> aux;

    if (!file1)
    {
        cout << "o arquivo 1 não pode ser aberto, o programa será fechado!" << endl;
        return;
    }

    int cont = 0;
    while (file1)
    {
        if (coluna == 5)
            coluna = 1;
        getline(file1, palavra);
        cout << "\n";
        cont++;
        cout << cont << "° - linha" << endl;
        cout << palavra << endl;
        output = const_cast<char *>(palavra.c_str());
        token = strtok(output, ",");
        while (token != NULL)
        {
            if (coluna == 5)
            { 
                key = string(token);
                cout << key << endl;
                classes2[key].insert(linha);
                token = strtok(NULL, ",");
                break;
            }
            key = to_string(coluna) + ", " + string(token);
            linhaStr = to_string(linha);
            texto[key].push_back(linhaStr);
            token = strtok(NULL, ",");
            if (coluna < 4)
            {
                string teste;
                teste = to_string(coluna) + ", " + string(token);
                aux.push_back(teste);
            }
            coluna++;
        }
        antesCombinacao1.push(aux);
        aux.clear();
        linha++;
    }
    getchar();
    getchar();
    file1.close();
    auto end = std::chrono::steady_clock::now();
    std::chrono::duration<double> elapsed_seconds = end-start;
    std::cout << "tempo: " << elapsed_seconds.count() <<endl;
}
~~~

É possível ver nessa função que a métodos para tokenizar, inserir na Hash e separar por classes, é uma única função para resolver a primeira etapa. Vale ressaltar que estou fazendo a programação orientada a objetos, assim os valores se encontram públicos, para que o usuário possa voltar e fazer o mesmo processo alterando os valores já setados, se assim preferir. 

Ilustração: <p>

![image](https://user-images.githubusercontent.com/78708394/197238271-dc03a069-d6c3-4ec0-a2f0-ab71ef59f918.png)

Menu: <p>
![menu etapa 1](https://user-images.githubusercontent.com/78708394/197241245-1623224e-8711-44db-941a-58dbb70e3634.png)