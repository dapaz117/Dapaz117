
-- CHAT HUB V1
-- Interface demonstrativa para Roblox Studio
-- LocalScript em StarterPlayerScripts

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "ChatHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local purple = Color3.fromRGB(155, 95, 255)
local dark = Color3.fromRGB(12, 11, 20)
local panel = Color3.fromRGB(25, 23, 38)
local white = Color3.fromRGB(245, 240, 255)

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(850, 540)
main.Position = UDim2.new(.5, -425, .5, -270)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0
main.Parent = gui

Instance.new("UICorner", main).CornerRadius =
    UDim.new(0, 12)

local stroke = Instance.new("UIStroke")
stroke.Color = purple
stroke.Transparency = .35
stroke.Parent = main

local scale = Instance.new("UIScale")
scale.Scale = .8
scale.Parent = main

-- HEADER
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 48)
header.BackgroundColor3 = panel
header.BorderSizePixel = 0
header.Parent = main

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -110, 1, 0)
title.Position = UDim2.fromOffset(15, 0)
title.BackgroundTransparency = 1
title.Text = "CHAT HUB  |  V1.0"
title.TextColor3 = purple
title.Font = Enum.Font.GothamBold
title.TextSize = 19
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = header

local function topButton(text, x)
    local b = Instance.new("TextButton")
    b.Size = UDim2.fromOffset(38, 32)
    b.Position = UDim2.new(1, x, 0, 8)
    b.BackgroundColor3 = dark
    b.Text = text
    b.TextColor3 = white
    b.TextSize = 17
    b.Parent = header
    return b
end

local minimize = topButton("—", -85)
local close = topButton("×", -43)

-- SIDEBAR
local sidebar = Instance.new("ScrollingFrame")
sidebar.Position = UDim2.fromOffset(10, 58)
sidebar.Size = UDim2.new(0, 205, 1, -68)
sidebar.BackgroundColor3 = panel
sidebar.BorderSizePixel = 0
sidebar.ScrollBarThickness = 3
sidebar.CanvasSize = UDim2.new()
sidebar.AutomaticCanvasSize = Enum.AutomaticSize.Y
sidebar.Parent = main

local sideLayout = Instance.new("UIListLayout")
sideLayout.Padding = UDim.new(0, 6)
sideLayout.Parent = sidebar

local sidePad = Instance.new("UIPadding")
sidePad.PaddingTop = UDim.new(0, 8)
sidePad.PaddingLeft = UDim.new(0, 7)
sidePad.PaddingRight = UDim.new(0, 7)
sidePad.Parent = sidebar

-- CONTENT
local content = Instance.new("Frame")
content.Position = UDim2.fromOffset(225, 58)
content.Size = UDim2.new(1, -235, 1, -68)
content.BackgroundColor3 = dark
content.BorderSizePixel = 0
content.ClipsDescendants = true
content.Parent = main

local pages = {}
local tabs = {}

local options = {
    ["Farm"] = {
        "Main Farm",
        "Farm demonstrativo",
        "Configuração de nível",
        "Maestria - painel",
        "Configurações gerais"
    },
    ["Fishing"] = {
        "Painel de pesca",
        "Mostrar informações",
        "Configurações de pesca"
    },
    ["Islands"] = {
        "Lista de ilhas",
        "Mostrar destinos",
        "Informações das ilhas"
    },
    ["Quest/Items"] = {
        "Catálogo de itens",
        "Lista de missões",
        "Mostrar informações"
    },
    ["Fruits/Raid"] = {
        "Catálogo de frutas",
        "Painel de raids",
        "Informações de frutas"
    },
    ["Stats"] = {
        "Painel de atributos",
        "Mostrar estatísticas",
        "Configurações"
    },
    ["Teleport"] = {
        "Destinos de demonstração",
        "Mostrar localização",
        "Configurações"
    },
    ["Status"] = {
        "Informações do personagem",
        "Mostrar vida",
        "Mostrar velocidade"
    },
    ["Visual"] = {
        "Tema roxo",
        "Brilho da interface",
        "Mostrar efeitos"
    },
    ["Shop"] = {
        "Catálogo demonstrativo",
        "Mostrar produtos",
        "Informações da loja"
    },
    ["Misc"] = {
        "Interface compacta",
        "Notificações",
        "Configurações extras"
    }
}

local function createPage(name)
    local page = Instance.new("ScrollingFrame")
    page.Size = UDim2.fromScale(1, 1)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.CanvasSize = UDim2.new()
    page.Visible = false
    page.Parent = content

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 9)
    layout.Parent = page

    local padding = Instance.new("UIPadding")
    padding.PaddingTop = UDim.new(0, 5)
    padding.PaddingLeft = UDim.new(0, 5)
    padding.PaddingRight = UDim.new(0, 5)
    padding.Parent = page

    pages[name] = page
    return page
end

local function heading(page, text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -5, 0, 42)
    label.BackgroundColor3 = panel
    label.Text = text
    label.TextColor3 = white
    label.Font = Enum.Font.GothamBold
    label.TextSize = 17
    label.Parent = page
    Instance.new("UICorner", label).CornerRadius =
        UDim.new(0, 7)
end

local function addToggle(page, name)
    local enabled = false

    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, -5, 0, 48)
    row.BackgroundColor3 = panel
    row.BorderSizePixel = 0
    row.Parent = page

    Instance.new("UICorner", row).CornerRadius =
        UDim.new(0, 7)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -85, 1, 0)
    label.Position = UDim2.fromOffset(12, 0)
    label.BackgroundTransparency = 1
    label.Text = name
    label.TextColor3 = white
    label.Font = Enum.Font.Gotham
    label.TextSize = 13
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = row

    local button = Instance.new("TextButton")
    button.Size = UDim2.fromOffset(60, 29)
    button.Position = UDim2.new(1, -70, .5, -14)
    button.BackgroundColor3 = Color3.fromRGB(65, 60, 75)
    button.Text = "OFF"
    button.TextColor3 = white
    button.Font = Enum.Font.GothamBold
    button.TextSize = 12
    button.Parent = row

    Instance.new("UICorner", button).CornerRadius =
        UDim.new(1, 0)

    button.MouseButton1Click:Connect(function()
        enabled = not enabled
        button.Text = enabled and "ON" or "OFF"
        button.BackgroundColor3 = enabled
            and purple
            or Color3.fromRGB(65, 60, 75)

        print(name, enabled and "ATIVADO" or "DESATIVADO")
    end)
end

local function addAction(page, name)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -5, 0, 43)
    button.BackgroundColor3 = panel
    button.Text = name .. "  →"
    button.TextColor3 = white
    button.Font = Enum.Font.GothamMedium
    button.TextSize = 13
    button.Parent = page

    Instance.new("UICorner", button).CornerRadius =
        UDim.new(0, 7)

    button.MouseButton1Click:Connect(function()
        print("Selecionado:", name)
    end)
end

local categories = {
    "Farm", "Fishing", "Islands", "Quest/Items",
    "Fruits/Raid", "Stats", "Teleport",
    "Status", "Visual", "Shop", "Misc"
}

local function selectCategory(name)
    for n, page in pairs(pages) do
        page.Visible = n == name
    end

    for n, tab in pairs(tabs) do
        tab.BackgroundColor3 = n == name
            and Color3.fromRGB(67, 38, 105)
            or panel
    end
end

for _, name in ipairs(categories) do
    local page = createPage(name)

    heading(page, "Configurações de " .. name)

    for _, option in ipairs(options[name]) do
        addToggle(page, option)
    end

    addAction(page, "Aplicar configurações")

    local tab = Instance.new("TextButton")
    tab.Size = UDim2.new(1, 0, 0, 43)
    tab.BackgroundColor3 = panel
    tab.Text = "  ◈  " .. name
    tab.TextColor3 = white
    tab.Font = Enum.Font.GothamMedium
    tab.TextSize = 13
    tab.TextXAlignment = Enum.TextXAlignment.Left
    tab.Parent = sidebar

    Instance.new("UICorner", tab).CornerRadius =
        UDim.new(0, 6)

    tabs[name] = tab

    tab.MouseButton1Click:Connect(function()
        selectCategory(name)
    end)
end

selectCategory("Farm")

-- MINIMIZAR
local minimized = false

minimize.MouseButton1Click:Connect(function()
    minimized = not minimized
    sidebar.Visible = not minimized
    content.Visible = not minimized
    main.Size = minimized
        and UDim2.fromOffset(850, 48)
        or UDim2.fromOffset(850, 540)
end)

-- FECHAR
close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- ESCALA
local scaleButton = Instance.new("TextButton")
scaleButton.Size = UDim2.fromOffset(130, 30)
scaleButton.Position = UDim2.new(1, -145, 1, -38)
scaleButton.BackgroundColor3 = panel
scaleButton.Text = "Escala: 0.8"
scaleButton.TextColor3 = white
scaleButton.Parent = main

local scales = {0.65, 0.8, 0.9, 1}
local scaleIndex = 2

scaleButton.MouseButton1Click:Connect(function()
    scaleIndex = scaleIndex % #scales + 1
    scale.Scale = scales[scaleIndex]
    scaleButton.Text = "Escala: " .. scales[scaleIndex]
end)

-- ARRASTAR
local UIS = game:GetService("UserInputService")
local dragging = false
local dragStart
local startPosition

header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

print("CHAT HUB V1 carregado!")
