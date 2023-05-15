
![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)

## 1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao":16*

## 1.3 Informar a UC

*Será perguntado se existe uma UC para faturamento, caso exista será efetuado a consulta no endpoint (/api/instalacao/numero/{numeroInstalacao}):*

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/a1b74053-f765-4598-b90b-dfed7d9c8432)






## 1.4 Aprovação do Projeto 

*Nesta etapa de aprovação prévia de projeto será iniciado um protocolo, número de atividade e nota de serviço.*



## 1.5 Informar Dados da Instalação

*Iremos  consultar o endpoint (/api/internal/getendereco/{cep})*

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/5ae7d03a-49f9-4c1d-a02a-39e55d949a83)


##  1.6 Informar Dados do Cliente 

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido* 

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/5cd1bf22-1c8b-4049-a2de-e7a319b4f336)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/8f0e7c5b-79f6-468a-9bf7-da915b66eb1b)




## 1.7 Informar Dados do Projeto

*Necessário informar dados do projeto para complemento do json* 



## 1.8 Confirmar Envio do Pedido 

*No momento de confirmar pedido será realizado post no endpoints (/api/criarProjeto/validarprojeto)*

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/24a0da3b-8203-4c75-ae53-02a0bdf8d5f4)


![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/ee7af702-e4c8-4c38-b41a-2b276dbd2ad0)



## 1.9 Anexar Arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/209b3e5b-77d0-49b7-a626-5d2c4796230d)

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/05f60260-1121-4e49-862a-1dc1056134d4)

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/a97dd8d3-4020-42fa-a6db-698a72b3fca1)

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/7cdbf9cd-7cf9-424c-b743-c18e4aa5c383)


![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/6ddfa44f-8472-449a-8bd7-6c760893fe76)


![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/56253635-fef6-437d-a0a1-c237c8f43434)

*Após anexar os arquivos devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={código do projeto})*

![image](https://github.com/rfarisil/16-e-17-Liga-o-existente-com-gerador-sem-paralelismo-BT-ou-MT-/assets/124386955/b8d35118-87f3-4ba5-a123-f57846a45be4)



### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "cd_Classificacao": 16,
    "Email_Profissional_Responsavel": "teste@teste.com",    
    "cd_Uc": 140,
    "ds_Titulo": "Teste fluxo 16",
    "Vl_Potencia_Gerador": 60,
    "Vl_Fator_Potencia": 70,
    "Vl_Tensao_Saida": 80,
    "dt_Ligacao_Prevista": "2023-02-16",
    "projetoInformacoesAdicionais": {
        "latitude": "-11.1",
        "longitude": "-22.2",
        "InscricaoEstadual": "000.000.000.000",
        "InscricaoEstadualUf": "0",
        "InscricaoEstadualIsento": "0",
        "InscricaoMunicipal": null
    },   
    "cliente": {
        "tipoPessoa": 1,
        "razaoSocial": "Cliente Teste",
        "cnpj": "39096655000140",
        "nomeFantasia": "Teste Nome fantasia",
        "dataInicioAtividadeEconomica": "10/01/2021",
        "IdFinalidadeUso": 280,
        "codigoNaturezaJuridica": "213-5",
        "telefone": "19-32323232",
        "celular": "19-998999999",
        "email": "andrebenincasa@email.com"
    },
    "enderecoCorrespondencia": {
        "eIgualEnderecoInstalacao": true
    },
    "contatoComercial": {
        "eIgualProfissionalResponsavel": true
    }
}
```

</p>
</details>



🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F16%20e%2017%20%2D%20Liga%C3%A7%C3%A3o%20existente%20com%20gerador%20sem%20paralelismo&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)

______________________________________________________________________________
