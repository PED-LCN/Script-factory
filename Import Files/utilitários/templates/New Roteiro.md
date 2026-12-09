<%*
// Script Factory — gerador de projetos
// Executar pelo comando Templater: Insert New Roteiro.
const vault = tp.app.vault;
const { Notice, TFile, TFolder } = tp.obsidian;

// CONFIGURAÇÕES
const ROOT = "Script Factory";
const TEMPLATES = "utilitários/templates";
const PROJECT_TEMPLATE = "Project Roteiro Template.md";
const CHAPTER_TEMPLATE = "Chapters Roteiro.md";
const SCRIPT_TEMPLATE = "Roteiro Completo Template.md";
const DIRECTION_TEMPLATE = "Direção Completa Template.md";

// ENTRADA E VALIDAÇÃO
const input = await tp.system.prompt("Nome do novo roteiro");
const name = input?.trim();
if (!name) {
    new Notice("Criação cancelada.");
    return tR;
}

if (/[\\/:*?"<>|#\[\]^\x00-\x1f]/.test(name) ||
    name === "." || name === ".." || /[. ]$/.test(name) ||
    name.startsWith(".") || /^(CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])(?:\.|$)/i.test(name)) {
    new Notice("Nome de projeto inválido.");
    return tR;
}

const createIntro = await tp.system.suggester(
    ["Sim", "Não"], [true, false], false,
    "Criar capítulo de introdução?"
);
if (createIntro == null) return tR;

const projectPath = `${ROOT}/${name}`;
const chaptersPath = `${projectPath}/Capítulos`;
const researchPath = `${projectPath}/Pesquisa`;

let started = false;
try {
    if (await vault.adapter.exists(projectPath)) {
        new Notice("Já existe um projeto com esse nome. Nada foi alterado.");
        return tR;
    }

    const rootFolder = vault.getAbstractFileByPath(ROOT);
    if (rootFolder && !(rootFolder instanceof TFolder)) {
        throw new Error(`O caminho ${ROOT} não é uma pasta.`);
    }

    function getTemplate(filename) {
        const file = vault.getAbstractFileByPath(`${TEMPLATES}/${filename}`);
        if (!(file instanceof TFile)) {
            throw new Error(`Template não encontrado: ${filename}`);
        }
        return file;
    }

    // Validar dependências antes de criar qualquer pasta.
    const projectTemplate = getTemplate(PROJECT_TEMPLATE);
    const chapterTemplate = createIntro ? getTemplate(CHAPTER_TEMPLATE) : null;
    const scriptTemplate = getTemplate(SCRIPT_TEMPLATE);
    const directionTemplate = getTemplate(DIRECTION_TEMPLATE);
    const scriptContent = await vault.read(scriptTemplate);
    const directionContent = await vault.read(directionTemplate);
    if (!scriptContent.trim() || !directionContent.trim()) {
        throw new Error("Um dos templates de visualização está vazio.");
    }

    // PASTAS
    if (!rootFolder) await vault.createFolder(ROOT);
    await vault.createFolder(projectPath);
    started = true;
    await vault.createFolder(chaptersPath);
    await vault.createFolder(researchPath);

    // PROJECT — Templater processa as variáveis no contexto da nova nota.
    const projectFile = await tp.file.create_new(
        projectTemplate, "Project", false, projectPath
    );
    if (!projectFile) throw new Error("Falha ao criar Project.md.");

    // VISUALIZAÇÕES — cópia de Markdown + DataviewJS, sem reprocessar templates.
    await vault.create(`${projectPath}/Roteiro Completo.md`, scriptContent);
    await vault.create(`${projectPath}/Direção Completa.md`, directionContent);

    // INTRODUÇÃO OPCIONAL
    if (createIntro) {
        const chapterFile = await tp.file.create_new(
            chapterTemplate, "00 - Introdução", false, chaptersPath
        );
        if (!chapterFile) throw new Error("Falha ao criar a introdução.");
        await tp.app.fileManager.processFrontMatter(chapterFile, fm => {
            fm.chapter_order = 0;
            fm.project = `[[${projectPath}/Project]]`;
        });
    }

    // FINALIZAÇÃO — nova aba, preservando a nota que acionou o comando.
    new Notice(`Projeto "${name}" criado com sucesso!`);
    await tp.app.workspace.getLeaf(true).openFile(projectFile);
} catch (error) {
    console.error("Script Factory:", error);
    const message = error?.message ?? String(error);
    new Notice(`Erro: ${message}${started ? " Verifique a pasta parcialmente criada." : ""}`, 10000);
}
%>
