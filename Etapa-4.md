Na etapa 4 foi feita uma função que simula uma memória cache, memória de troca, nesse espaço é feito todo o processamento feito anteriormente com finalidade de encontrar possíveis números já tratados. Para isso, vamos entrar mais a fundo na funcionalidade. Para cada nova permutação, busca em cache se há resultado já processado. Em caso afirmativo, apenas testa as classes para o resultado. Caso contrário, faz a computação envolvida no processo novamente. 

Para essa etapa utilizei a seguinte função para fazer as operações:

~~~
void cashHash(){
    auto start = std::chrono::steady_clock::now();
    cout<<"======Cash-Hash======"<<endl;
    queue<vector<string>> help = combinacoes;
    vector<string> help2;
    vector<int> auxInterseccoes;

    while (!help.empty())
    {
        help2 = help.front();
        help.pop();
        for (auto &i : help2){ 
            char vetor[25];
            strcpy(vetor, i.c_str());
            char *token = strtok(vetor, "-");
            cout<<i<<endl;
            string chave = (string) token;
            cout<<chave<<endl;
            if (texto.find(chave) != texto.end()) {
                vector<int> auxT;
                for(auto j:texto.find(chave)->second){
                    auxT.push_back(stoi(j));   
                }
                string key = string(i);
                cash[key] = auxT;
            }            
        }
        cout << endl;
        help2.clear();
    }
    auto end = std::chrono::steady_clock::now();
    std::chrono::duration<double> elapsed_seconds = end-start;
    std::cout << "tempo: " << elapsed_seconds.count() <<endl;
}
~~~

Ilustração: <p>

![etapa 4](https://user-images.githubusercontent.com/78708394/197239728-617f40e4-7960-46ec-87a1-bbe6236eb0f9.png)

<strong>Menu</strong><p>
![menu etapa 4](https://user-images.githubusercontent.com/78708394/197241358-54ce980a-da46-4f06-808a-0beaf65d6048.png)