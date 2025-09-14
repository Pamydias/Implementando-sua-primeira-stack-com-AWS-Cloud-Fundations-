# Implementando-sua-primeira-stack-com-AWS-Cloud-Fundations-
Assista todas as vídeo-aulas sobre CloudFormation.

Entenda conceitos-chave:

Stack → conjunto de recursos AWS gerenciados como uma unidade.

Template → arquivo YAML ou JSON que define os recursos.

Recursos comuns → EC2, S3, Lambda, IAM.

Parâmetros e Outputs → para flexibilizar templates.

2. Criar o template CloudFormation

Defina o template YAML ou JSON com os recursos que você quer criar.

Exemplo básico em YAML:

AWSTemplateFormatVersion: '2010-09-09'
Description: Minha primeira stack na AWS
Resources:
  MeuBucketS3:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: meu-primeiro-bucket-pamela
Outputs:
  BucketName:
    Description: Nome do bucket criado
    Value: !Ref MeuBucketS3


Salve o arquivo como cloudformation_template.yaml.

3. Criar a Stack

No console AWS → CloudFormation → Create stack → With new resources (standard).

Faça upload do seu template YAML.

Preencha parâmetros (se houver).

Revise e crie a Stack.

💡 Observe os recursos criados no console da AWS (S3, EC2, Lambda, etc.)

4. Testar e validar

Verifique se todos os recursos foram criados corretamente.

Veja os Outputs no CloudFormation.

Teste funcionalidades básicas dos recursos (ex: fazer upload de arquivo no bucket S3 criado).

5. Documentar no GitHub

📂 Estrutura sugerida:

cloudformation-primeira-stack
 ┣ 📂 images                  # prints do console AWS e outputs
 ┣ 📜 README.md               # documentação detalhada
 ┗ 📜 cloudformation_template.yaml   # template CloudFormation


No README.md, inclua:

Descrição do desafio.

Objetivos de aprendizagem.

Passo a passo da criação da stack.

Prints do console da AWS.

Insights aprendidos (ex: importância de versionar templates, parametrização, outputs).

6. Publicar e entregar

Faça o push do repositório no GitHub.

Copie o link.

No portal da DIO → clique em “Entregar Projeto”, insira o link e escreva uma breve descrição, por exemplo:
“Projeto de primeira Stack CloudFormation com documentação, template YAML e prints de execução”
