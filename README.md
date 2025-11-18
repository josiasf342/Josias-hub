-- Josias Hub Menu - LocalScript (coloque em StarterPlayerScripts ou StarterGui)

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

-- Variáveis de controle
local aimEnabled = false
local autoFarmEnabled = false
local autoFarmLevelEnabled = false
local aimbotSkillsEnabled = false

-- Criar ScreenGui e elementos principais
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "JosiasHubMenu"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.Enabled = false

local overlay = Instance.new("Frame")
overlay.BackgroundColor3 = Color3.new(0, 0, 0)
overlay.BackgroundTransparency = 0.6
overlay.Size = UDim2.new(1, 0, 1, 0)
overlay.Parent = ScreenGui

local menuFrame = Instance.new("Frame")
menuFrame.Size = UDim2.new(0, 250, 0, 320)
menuFrame.Position = UDim2.new(0.5, -125, 0.5, -160)
menuFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
menuFrame.BorderSizePixel = 0
menuFrame.Parent = ScreenGui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 50)
title.BackgroundTransparency = 1
title.Text = "Josias Hub"
title.Font = Enum.Font.SourceSansBold
title.TextSize = 28
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Parent = menuFrame

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, -20, 0, 70)
statusLabel.Position = UDim2.new(0, 10, 0, 50)
statusLabel.BackgroundTransparency = 1
statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
statusLabel.TextWrapped = true
statusLabel.Font = Enum.Font.SourceSans
statusLabel.TextSize = 18
statusLabel.Parent = menuFrame

local function updateStatus()
    statusLabel.Text = ("Status:
Aimbot: %s
Auto Farm: %s
Auto Farm Level: %s
Aimbot Skills: %s")
        :format(
            aimEnabled and "Ativado" or "Desativado",
            autoFarmEnabled and "Ativado" or "Desativado",
            autoFarmLevelEnabled and "Ativado" or "Desativado",
            aimbotSkillsEnabled and "Ativado" or "Desativado"
        )
end
updateStatus()

local function createButton(text, yPos, toggleVarName, onToggle)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -20, 0, 40)
    button.Position = UDim2.new(0, 10, 0, yPos)
    button.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Font = Enum.Font.SourceSansBold
    button.TextSize = 20
    button.Text = text
    button.Parent = menuFrame

    button.MouseButton1Click:Connect(function()
        _G[toggleVarName] = not _G[toggleVarName]
        button.Text = (_G[toggleVarName] and "Desativar " or "Ativar ") .. text
        if onToggle then onToggle(_G[toggleVarName]) end
        updateStatus()
    end)

    return button
end

-- Inicializar variáveis globais para botões
_G.aimEnabled = aimEnabled
_G.autoFarmEnabled = autoFarmEnabled
_G.autoFarmLevelEnabled = autoFarmLevelEnabled
_G.aimbotSkillsEnabled = aimbotSkillsEnabled

local aimbotButton = createButton("Aimbot", 130, "aimEnabled", function(v) aimEnabled = v end)
local autoFarmButton = createButton("Auto Farm", 180, "autoFarmEnabled", function(v) autoFarmEnabled = v end)
local autoFarmLevelButton = createButton("Auto Farm Level", 230, "autoFarmLevelEnabled", function(v) autoFarmLevelEnabled = v end)
local aimbotSkillsButton = createButton("Aimbot Skills", 280, "aimbotSkillsEnabled", function(v) aimbotSkillsEnabled = v end)

-- Alternar menu com tecla M
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.M then
        ScreenGui.Enabled = not ScreenGui.Enabled
    end
end)

-- Exemplo de uso no loop, adapte para seu código real:
RunService.RenderStepped:Connect(function()
    if aimEnabled then
        -- Lógica do aimbot aqui
    end
    if autoFarmEnabled then
        -- Lógica do auto farm aqui
    end
    if autoFarmLevelEnabled then
        -- Lógica auto farm level aqui
    end
    if aimbotSkillsEnabled then
        -- Lógica aimbot skills aqui
    end
end)

print("Josias Hub menu carregado. Pressione M para abrir/fechar.")
