
-- CHAT HUB V1
-- Interface para projeto próprio no Roblox Studio

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "ChatHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local purple = Color3.fromRGB(151, 93, 255)
local dark = Color3.fromRGB(13, 12, 22)
local panel = Color3.fromRGB(25, 23, 39)

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(680, 420)
main.Position = UDim2.new(0.5, -340, 0.5, -210)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0
main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = main

local scale = Instance.new("UIScale")
scale.Scale = 0.85
scale.Parent = main

-- Cabeçalho
local header = Instance.new("TextLabel")
header.Size = UDim2.new(1, -70, 0, 42)
header.Position = UDim2.fromOffset(12, 0)
header.BackgroundTransparency = 1
header.Text = "CHAT HUB"
header.TextColor3 = purple
header.TextSize = 19
header.Font = Enum.Font.GothamBold
header.TextXAlignment = Enum.TextXAlignment.Left
header.Parent = main

-- Minimizar
local minimize = Instance.new("TextButton")
minimize.Size = UDim2.fromOffset(30, 30)
minimize.Position = UDim2.new(1, -72, 0, 6)
minimize.Text = "—"
minimize.TextColor3 = Color3.new(1,1,1)
minimize.BackgroundColor3 = panel
minimize.Parent = main

-- Fechar
local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(30, 30)
close.Position = UDim2.new(1, -36, 0, 6)
close.Text = "×"
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = panel
close.Parent = main

-- Menu lateral
local sidebar = Instance.new("Frame")
sidebar.Position = UDim2.fromOffset(8, 48)
sidebar.Size = UDim2.new(0, 190, 1, -56)
sidebar.BackgroundColor3 = panel
sidebar.Parent = main

local sideLayout = Instance.new("UIListLayout")
sideLayout.Padding = UDim.new(0, 5)
sideLayout.Parent = sidebar

local sidePadding = Instance.new("UIPadding")
sidePadding.PaddingTop = UDim.new(0, 7)
sidePadding.PaddingLeft = UDim.new(0, 6)
sidePadding.PaddingRight = UDim.new(0, 6)
sidePadding.Parent = sidebar

-- Painel de conteúdo
local content = Instance.new("Frame")
content.Position = UDim2.fromOffset(207, 48)
content.Size = UDim2.new(1, -215, 1, -56)
content.BackgroundColor3 = dark
content.Parent = main

local pages = {}

local function createPage(name)
    local page = Instance.new("ScrollingFrame")
    page.Name = name
    page.Size = UDim2.fromScale(1, 1)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.Visible = false
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.CanvasSize = UDim2.new()
    page.Parent = content

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 8)
    layout.Parent = page

    pages[name] = page
    return page
end

local function addLabel(page, text)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -8, 0, 32)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.new(1,1,1)
    label.TextSize = 17
    label.Font = Enum.Font.GothamBold
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = page
end

local function addButton(page, text, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -8, 0, 39)
    button.BackgroundColor3 = panel
    button.Text = text
    button.TextColor3 = Color3.new(1,1,1)
    button.TextSize = 13
    button.Font = Enum.Font.Gotham
    button.Parent = page

    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = button

    button.MouseButton1Click:Connect(callback or function() end)
    return button
end

local categories = {
    "Farm", "Fishing", "Islands", "Quest/Items",
    "Fruits/Raid", "Stats", "Teleport",
    "Status", "Visual", "Shop", "Misc"
}

for _, name in ipairs(categories) do
    local page = createPage(name)

    addLabel(page, name)

    addButton(page, "Configurações de " .. name, function()
        print("Categoria selecionada: " .. name)
    end)

    local tab = Instance.new("TextButton")
    tab.Size = UDim2.new(1, 0, 0, 34)
    tab.BackgroundColor3 = panel
    tab.Text = "  ◈  " .. name
    tab.TextColor3 = Color3.new(1,1,1)
    tab.TextSize = 12
    tab.Font = Enum.Font.GothamMedium
    tab.TextXAlignment = Enum.TextXAlignment.Left
    tab.Parent = sidebar

    tab.MouseButton1Click:Connect(function()
        for _, p in pairs(pages) do
            p.Visible = false
        end

        page.Visible = true

        for _, child in ipairs(sidebar:GetChildren()) do
            if child:IsA("TextButton") then
                child.BackgroundColor3 = panel
            end
        end

        tab.BackgroundColor3 = Color3.fromRGB(65, 38, 105)
    end)
end

pages["Farm"].Visible = true

-- Minimizar e restaurar
local minimized = false

minimize.MouseButton1Click:Connect(function()
    minimized = not minimized
    sidebar.Visible = not minimized
    content.Visible = not minimized
    main.Size = minimized
        and UDim2.fromOffset(680, 42)
        or UDim2.fromOffset(680, 420)
end)

close.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- Arrastar janela
local UserInputService = game:GetService("UserInputService")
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

UserInputService.InputChanged:Connect(function(input)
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

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

print("Chat Hub V1 carregado!")
