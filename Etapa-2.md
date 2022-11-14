Na etapa 2 vamos ler o arquivo T. Vamos pegar esse arquivo e trata-lo de forma semelhante a etapa 1, mas em vez de colocar esses dados dentro de uma hash estou colocando em uma Fila. Depois de ter inserido esses dados em filas comparei com os elementos da hash, selecionando os itens em comum. Feito isso realizei combinações com os dados em comum. Armazenei todos esses dados em um segundo Vector.


~~~
void iniciaCombinacao()
{
    auto start = std::chrono::steady_clock::now();
    queue<vector<string>> help = antesCombinacao2;
    vector<string> ini;
    int perm[3] = {0};
    int index = 1;
    for (int i = 0; i < 50; i++)
    {
        ini = help.front();
        help.pop();
        for (index = 1; index <= 3; index++)
            combinate(ini, perm, 0, 3, index);
        ini.clear();
        combinacoes.push(allCombinatesLine);

        allCombinatesLine.clear();
    }
    auto end = std::chrono::steady_clock::now();
    std::chrono::duration<double> elapsed_seconds = end-start;
    std::cout << "tempo: " << elapsed_seconds.count() <<endl;
}
~~~

Essa função acima inicia a combinação e joga em uma segunda função que faz de fato as combinações:

~~~
void combinate(vector<string> vector, int perm[], int index, int n, int k)
{
    auto start = std::chrono::steady_clock::now();
    static int count = 0;
    if (count == k)
    {
        auxCombinates.assign("");

        for (int i = 0; i < n; i++)
            if (perm[i])
                auxCombinates.append(vector.at(i)).append("-");

        if (!auxCombinates.empty())
        {
            auxCombinates.erase(auxCombinates.end() - 1);
            allCombinatesLine.push_back(auxCombinates);
        }
    }
    else if ((n - index) >= (k - count))
    {
        perm[index] = 1;
        count++;
        combinate(vector, perm, index + 1, n, k);

        perm[index] = 0;
        count--;
        combinate(vector, perm, index + 1, n, k);
    }
    auto end = std::chrono::steady_clock::now();
    std::chrono::duration<double> elapsed_seconds = end-start;
    std::cout << "tempo: " << elapsed_seconds.count() <<endl;
}
~~~

Após feitas as combinações eu uso uma outra função para printar, mas a lógica de combinação está toda na função acima.

Ilustração: <p>

![etapa 2](https://user-images.githubusercontent.com/78708394/197240421-2064cae4-452f-4952-90e4-0c1c3ac61665.png)

<strong>Menu</strong><p>
![menu etapa 2](https://user-images.githubusercontent.com/78708394/197241288-577cec32-de0a-4f89-a259-23d82bed7302.png)
