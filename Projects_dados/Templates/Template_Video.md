<%*
let title = tp.file.title;

const allTopics = ["Tópico 1", "Tópico 2", "..."]; 
const allVideoTypes = ["Tipo 1", "Tipo 2", "..."]; 


let selectedTags = [];
let selectedTopics = [];


if (title.startsWith("Sem Título") || title.startsWith("Untitled")) {
    title = await tp.system.prompt("Qual é o título do vídeo?");
	
	if (!title) {
        new Notice("Criação de nota cancelada.");
        return ""; // Interrompe o script
    }
	
	const availableTypes = [...allVideoTypes];
	let chosenType;
	
	while (chosenType = await tp.system.suggester(availableTypes, availableTypes, false, "Selecione um tipo de vídeo (Pressione Esc para finalizar)")) {
	    selectedTags.push(chosenType);
	    availableTypes.splice(availableTypes.indexOf(chosenType), 1);
	}
	
	//const topic = await tp.system.suggester(allTopics, allTopics, false, "Selecione o tópico principal");

	const availableTopics = [...allTopics];
	let chosenTopic;
	
	while (chosenTopic = await tp.system.suggester(availableTopics, availableTopics, false, "Selecione os Tópicos (Pressione Esc para finalizar)")){
		selectedTopics.push(chosenTopic);
		availableTopics.splice(availableTopics.indexOf(chosenTopic), 1);
	}
    
    
    await tp.file.rename(title);
}

const folderPath = `Videos/${title}`;
const scriptFileName = `Roteiro - ${title}`;
const scriptPath = `${folderPath}/${scriptFileName}.md`;

const folder = this.app.vault.getAbstractFileByPath(folderPath);
if (!folder) {
    await this.app.vault.createFolder(folderPath);
}

const scriptFile = this.app.vault.getAbstractFileByPath(scriptPath);
if (!scriptFile) {

    await this.app.vault.create(scriptPath, ``);
}

const formatedTags = selectedTags.length > 0
    ? selectedTags.map(tag => `  - ${tag}`).join('\n')
    : "";
    
const formatedTopics = selectedTopics.length > 0
    ? selectedTopics.map(topic => `  - ${topic}`).join('\n')
    : "";



const descFilePath = `Projects_dados/Templates/Template_Descricao.md`;
const descFile = this.app.vault.getAbstractFileByPath(descFilePath);
let templateDescricao = "";
let formatedDescription = "";
if (descFile) {
    templateDescricao = await this.app.vault.read(descFile);
    let formatedDescription = "";
	console.log(templateDescricao);
	formatedDescription = JSON.stringify(templateDescricao);
	console.log(formatedDescription);
} else {
    new Notice("Arquivo 'Template_Descricao.md' não encontrado na pasta do template.");
}

tR = `---
tags:
${formatedTags}
titulo: "${title}"
descricao: ${JSON.stringify(templateDescricao)}
roteiro: "[[${scriptPath}|${scriptFileName}]]"
diretorio: "${folderPath}"
thumbnail:
data_inicial: ${tp.date.now("YYYY-MM-DD")}
data_prevista: ${tp.date.now("YYYY-MM-DD", 7)}
data_lancamento: 
status: Backlog
publicado: false
topicos: 
${formatedTopics}
url:
---

# 🎬 ${title}

## 📝 Anotações Gerais

- 

## 💡 Ideias de Thumbnail

- `;

%>