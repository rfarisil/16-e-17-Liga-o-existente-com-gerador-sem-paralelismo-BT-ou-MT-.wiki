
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


```
"enderecoInstalacao": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10"
    },
```

*Se endereço de correspondência for igual ao endereço de instalação alimentar “enderecoCorrespondencia” com as mesmas informações inseridas em “enderecoInstalacao”.*


##  1.6 Informar Dados do Cliente 

*Nessa etapa os dados são preenchidos automaticamente.* 

## 1.7 Informar Dados do Projeto

*Similar aos dados do serviço no PP antigo.* 

## 1.8 Confirmar Envio do Pedido 

*Confirmar envio.*

## 1.9 Anexar Arquivos 

*O projetista poderá salvar anexos no endpoint (/api/arquivos/salvararquivo.*
![image](https://user-images.githubusercontent.com/124386955/218477674-3a31c3e8-7024-483f-999d-46e175ea1e69.png)

*1.4 Será realizado um post no endpoint ("/api/criarProjeto/validarprojeto") Essa etapa será realizada após a etapa de Anexar Arquivos (1.9)*


### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "Vl_Potencia_Gerador": 850,
    "cd_Classificacao": 16,
    "tp_servico": "MT",
    "cd_Uc": 123,
    "cd_Classe": 1,
    "cd_cliente": 1,
    "id_Subclasse": 1,
    "dt_Art": "2022-07-06T18:39:35.497Z",
    "dt_Ligacao_Prevista": "2022-10-06T18:39:35.497Z",
    "in_Optante": "B",
    "ds_Titulo": "Teste criar projeto 81",
    "fg_Motor": 0,
    "fg_Disjuntor": 0,
    "fg_Optante": 1,
    "cd_Profissional_Responsavel": 359,
    "in_Viabilidade": 1,
    "in_Projeto": 0,
    "nr_Art": "785634527588736",
    "fg_Ligacao": false,
    "fg_Conexao": true,
    "cd_Uc_Vizinho": 0,
    "nr_Medidor_Vizinho": "987654",
    "cd_Categoria_Existente": 1,
    "cd_Categoria_Cadastrada": 1,
    "cd_Categoria_Escolhida": 1,
    "Vl_Carga_Total_Projetada": "850",
    "id_Finalidade_Uso": 1,
    "Cd_Tensao_Fornecimento": 829,
    "Vl_Trafo": 300,
    "Vl_Demanda": 250,
    "enderecoInstalacao": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10"
    },
    "enderecoCliente": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10"
    },
    "enderecoCorrespondencia": {
        "nr_Cep": "27259390",
        "nm_Logradouro": "R TRINTA E SETE",
        "nm_Bairro": "JD VILA RICA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10"
    },
    "analisePreviaProjeto": {
        "maisDeUmMedidor": false,
        "quantidadeMedidor": 0,
        "categoria": "string",
        "tensao": "string",
        "ramalSubterraneo": true,
        "medicaoPosteDist": true,
        "codigoClassificacao": 0,
        "necessariaAprovacaoPreviaProjeto": false,
        "possuiProjetoAprovado": true
    },
    "contatoComercial": {
        "nome": "JOSE",
        "sobrenome": "SILVA",
        "email": "teste@teste.com",
        "tipoPessoa": "1",
        "numeroDocumento": "39876543256",
        "tipoDocumento": "2",
        "contatos": [
            {
                "numeroTelefone": "87654345678",
                "tipoContato": "1"
            }
        ]
    },
    "projetoInformacoesAdicionais": {
        "latitude": "-11.11",
        "longitude": "-11.11",
        "cd_Fonte_Geradora": "2",
        "potencia_Gerador": "5",
        "carga_Atual": "5",
        "cd_Sistema_Compensacao": "01",
        "nr_Medidor_Vizinho": "987655",
        "fg_Necessita_Analise_Previa": false,
        "fg_Ligacao": false,
        "fg_Conexao": true,
        "fg_Autoriza_Entrega_Contrato_Fatura": true,
        "inscricaoEstadual": "4534534535",
        "inscricaoMunicipal": "356546",
        "fg_Altera_Carga_Consumo": true,
        "fg_Distancia_Rede_150_Metros": true,
        "cd_Categoria_Existente": 1,
        "cd_Categoria_Cadastrada": 1,
        "cd_Categoria_Escolhida": 1,
        "Id_Finalidade_Solic": 1,
        "Nm_Detalhes_Solicitacao": "Detalhe da Solicitação",
        "Cd_Operacao_Gerador": 1,
        "Cd_Tipo_Informacao_Desejada": 1
    },
    "instalacaoSap": {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "numero": 123,
        "endereco": {
            "cep": "string",
            "logradouro": "string",
            "bairro": "string",
            "distrito": "string",
            "numeroImovel": "string",
            "complemento": "string",
            "referencia": "string",
            "localizacao": "string",
            "codigoAer": "string",
            "tipoEndereco": "string",
            "descricaoMunicipio": "string",
            "descricaoUnidadeFederativa": "RS"
        },
        "situacaoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "descricaoSituacao": "Ativo",
        "classificacaoId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "descricaoClassificacao": "NA",
        "grupo": "B",
        "titular": {
            "numeroParceiro": "776354425",
            "documento": "87645344562"
        },
        "distribuidoraId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "usuarioDelegado": true,
        "parceiroNegocio": {
            "codigoFormaJuridica": "A",
            "codigoNumeroAtividade": "A",
            "codigoParceiroNegocio": 776354425,
            "codigoSegmento": 5,
            "codigoTipoDocumento": "1",
            "contato": {
                "numeroTelefone": "19997365423",
                "tipoContato": "1"
            },
            "dataNascimento": "1990-09-06T18:39:35.501Z",
            "endereco": {
                "cep": "93548008",
                "logradouro": "R IDAULINO LIMA DOS SANTOS",
                "bairro": "CANUDOS",
                "distrito": "",
                "numeroImovel": "98",
                "complemento": "",
                "referencia": "",
                "localizacao": "U",
                "codigoAer": "NHA001",
                "tipoEndereco": "1",
                "descricaoMunicipio": "NOVO HAMBURGO",
                "descricaoUnidadeFederativa": "RS"
            },
            "formaTratamento": "SR",
            "nome": "JOSE",
            "numeroDocumento": "84765365254",
            "sobreNome": "Silva",
            "possuiDebitos": true
        },
        "tensaoFornecimento": "220V"
    },
    "listaUnidadesAnexoG": [
        {
            "distribuicao_Energia": true,
            "vl_Distribuicao_Energia": 100,
            "cd_Uc": 123,
            "nm_Beneficiario": "JOSE SILVA",
            "nr_Doc_Beneficiario": "65467365423",
            "ds_Endereco": "Rua Jose Silva, 99. Campinas - SP"
        }
    ],
    "formularioAnexoF": {
        "nm_Titular": "string",
        "nr_Cpf_Cnpj": "string",
        "nr_Uc": "string",
        "logradouro": "string",
        "nr_Logradouro": "string",
        "nm_Bairro": "string",
        "nr_Cep": "string",
        "nm_Municipio": "string",
        "sg_Uf": "RS",
        "latitude": "string",
        "longitude": "string",
        "nr_Telefone": "string",
        "email": "string",
        "nm_Usina": "string",
        "outorga_Registro": true,
        "ceg": "string",
        "tp_Ato_Outorga_Registro": "string",
        "nr_Ato_Outorga_Registro": "string",
        "dt_Ato_Outorga_Registro": "2022-09-06T18:39:35.501Z",
        "padrao_Entrada": "string",
        "tipo_Atendimento": "string",
        "nr_Fases_Instalacao": "string",
        "cabos": "string",
        "cx_Medicao": "string",
        "demanda_Disponibilizada": "string",
        "carga_Instalada": "string",
        "disjuntor": 0,
        "inversores": [
            {
                "cd_Anexo_F": 0,
                "qtd_Total": 0,
                "fabricante": "string",
                "modelo": "string",
                "conexao": "string",
                "potencia_Nominal": 0
            }
        ],
        "modulos": [
            {
                "cd_Anexo_F": 0,
                "qtd_Total": 0,
                "fabricante": "string",
                "modelo": "string",
                "potencia_Pico": 0
            }
        ]
    },
    "cliente": {
        "tipoPessoa": 2,
        "nomeCompletoCliente": "Jose Silva 2",
        "nomeCliente": "Jose",
        "sobrenomeCliente": "Silva",
        "cpf": "24839436519",
        "cnpj": "",
        "dataNascimento": "1990-09-06T18:39:35.502Z",
        "telefone": "19983765345",
        "celular": "19998376546",
        "email": "teste@teste.com",
        "clienteNumeroPN": "715245676",
        "rg": "479942870"
    },
    "anexoVII": {
        "bancoCapacitores": [
            {
                "cd_Projeto": 0,
                "quantidade": 0,
                "potencia_Nominal_Kvar": 0,
                "tipo_Instalacao": "string",
                "modo_Operacao": "string",
                "detalhe_Modo_Operacao": "string"
            }
        ],
        "equipamentoHospitalar": [
            {
                "cd_Projeto": 0,
                "tipo_Equipamento": "string",
                "nr_Fases_Lado_Ca": "string",
                "potencia_Kva": 0,
                "equipamentoHospitalarAmplitude": [
                    {
                        "cd_anexo_vii_equipamento_hospital": 0,
                        "amplitude_percentual": " ",
                        "vl_ordem": 0
                    }
                ]
            }
        ]
    }
}

```

</p>
</details>

## 1.10 SOLICITAC 

## 2.0 Análise Prévia do Projeto 

## 3.0 Base GISD 



🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F16%20e%2017%20%2D%20Liga%C3%A7%C3%A3o%20existente%20com%20gerador%20sem%20paralelismo&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)

______________________________________________________________________________
