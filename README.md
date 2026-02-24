local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

-- Configurações de Coordenadas
local locs = {
    {Name = "TP AO PORTÃO", Pos = Vector3.new(372.79, 84.29, 2218.65)},
    {Name = "SALA PM", Pos = Vector3.new(817.99, 99.98, 2235.80)},
    {Name = "CENTRAL PM", Pos = Vector3.new(917.87, 100.00, 2396.88)},
    {Name = "BASE CRIMINAL", Pos = Vector3.new(-883.00, 93.82, 2076.59)}
}

-- Variáveis de Estado
local infJumpEnabled = false
local aimbotEnabled = false
local espEnabled = false
local minimized = false

-- Interface Principal
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "XeeiasHubMobilePC"
screenGui.Parent = player:WaitForChild("PlayerGui")
screenGui.ResetOnSpawn = false

-- Frame Principal
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 220, 0, 360) -- Ajustado para acomodar o novo botão
mainFrame.Position = UDim2.new(0.5, -110, 0.5, -180)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true 
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = mainFrame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -40, 0, 40)
title.Position = UDim2.new(0, 10, 0, 0)
title.Text = "Xeeias Hub"
title.BackgroundTransparency = 1
title.TextColor3 = Color3.new(1, 1, 1)
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.TextSize = 18
title.Parent = mainFrame

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 30, 0, 30)
minBtn.Position = UDim2.new(1, -35, 0, 5)
minBtn.Text = "-"
minBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
minBtn.TextColor3 = Color3.new(1, 1, 1)
minBtn.Font = Enum.Font.GothamBold
minBtn.Parent = mainFrame

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 5)
minCorner.Parent = minBtn

local buttonList = Instance.new("ScrollingFrame")
buttonList.Size = UDim2.new(1, -20, 1, -60)
buttonList.Position = UDim2.new(0, 10, 0, 50)
buttonList.BackgroundTransparency = 1
buttonList.CanvasSize = UDim2.new(0, 0, 1.6, 0) -- Aumentado para rolagem
buttonList.ScrollBarThickness = 4
buttonList.Parent = mainFrame

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 8)
layout.Parent = buttonList

-- Função Teleporte
local function tp(pos)
    local char = player.Character
    if char and char:FindFirstChild("HumanoidRootPart") then
        char.HumanoidRootPart.CFrame = CFrame.new(pos)
    end
end

-- Botões de TP
for _, data in ipairs(locs) do
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -10, 0, 40)
    b.Text = data.Name
    b.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.Gotham
    b.TextSize = 14
    b.Parent = buttonList
    local bC = Instance.new("UICorner") bC.CornerRadius = UDim.new(0, 6) bC.Parent = b
    b.MouseButton1Click:Connect(function() tp(data.Pos) end)
end

-- Botão Aimbot
local aimBtn = Instance.new("TextButton")
aimBtn.Size = UDim2.new(1, -10, 0, 40)
aimBtn.Text = "AIMBOT: OFF"
aimBtn.BackgroundColor3 = Color3.fromRGB(120, 80, 40)
aimBtn.TextColor3 = Color3.new(1, 1, 1)
aimBtn.Font = Enum.Font.GothamBold
aimBtn.Parent = buttonList
local aimC = Instance.new("UICorner") aimC.CornerRadius = UDim.new(0, 6) aimC.Parent = aimBtn

aimBtn.MouseButton1Click:Connect(function()
    aimbotEnabled = not aimbotEnabled
    aimBtn.Text = aimbotEnabled and "AIMBOT: ON" or "AIMBOT: OFF"
    aimBtn.BackgroundColor3 = aimbotEnabled and Color3.fromRGB(40, 80, 120) or Color3.fromRGB(120, 80, 40)
end)

-- Botão Infinite Jump
local jumpBtn = Instance.new("TextButton")
jumpBtn.Size = UDim2.new(1, -10, 0, 40)
jumpBtn.Text = "INF JUMP: OFF"
jumpBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)
jumpBtn.TextColor3 = Color3.new(1, 1, 1)
jumpBtn.Font = Enum.Font.GothamBold
jumpBtn.Parent = buttonList
local jC = Instance.new("UICorner") jC.CornerRadius = UDim.new(0, 6) jC.Parent = jumpBtn

jumpBtn.MouseButton1Click:Connect(function()
    infJumpEnabled = not infJumpEnabled
    jumpBtn.Text = infJumpEnabled and "INF JUMP: ON" or "INF JUMP: OFF"
    jumpBtn.BackgroundColor3 = infJumpEnabled and Color3.fromRGB(40, 120, 40) or Color3.fromRGB(120, 40, 40)
end)

-- BOTÃO ESP (NOVO)
local espBtn = Instance.new("TextButton")
espBtn.Size = UDim2.new(1, -10, 0, 40)
espBtn.Text = "ESP: OFF"
espBtn.BackgroundColor3 = Color3.fromRGB(80, 40, 120) -- Cor roxa para diferenciar
espBtn.TextColor3 = Color3.new(1, 1, 1)
espBtn.Font = Enum.Font.GothamBold
espBtn.Parent = buttonList
local espC = Instance.new("UICorner") espC.CornerRadius = UDim.new(0, 6) espC.Parent = espBtn

-- Lógica Visual do ESP
local function updateESP()
    for _, p in pairs(game.Players:GetPlayers()) do
        if p ~= player and p.Character then
            local highlight = p.Character:FindFirstChild("XeeiasESP")
            if espEnabled then
                if not highlight then
                    highlight = Instance.new("Highlight")
                    highlight.Name = "XeeiasESP"
                    highlight.Parent = p.Character
                end
                highlight.FillColor = Color3.fromRGB(255, 0, 0) -- Vermelho
                highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                highlight.FillTransparency = 0.4
                highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop -- Vê através da parede
            else
                if highlight then highlight:Destroy() end
            end
        end
    end
end

espBtn.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    espBtn.Text = espEnabled and "ESP: ON" or "ESP: OFF"
    espBtn.BackgroundColor3 = espEnabled and Color3.fromRGB(255, 0, 0) or Color3.fromRGB(80, 40, 120)
    updateESP()
end)

-- Atualizar ESP continuamente para novos personagens
RunService.Stepped:Connect(function()
    if espEnabled then updateESP() end
end)

-- Lógica do Aimbot
local function getClosestPlayer()
    local closest = nil
    local shortestDistance = math.huge
    for _, v in pairs(game.Players:GetPlayers()) do
        if v ~= player and v.Character and v.Character:FindFirstChild("HumanoidRootPart") and v.Character:FindFirstChild("Humanoid") and v.Character.Humanoid.Health > 0 then
            local distance = (v.Character.HumanoidRootPart.Position - player.Character.HumanoidRootPart.Position).Magnitude
            if distance < shortestDistance then
                closest = v
                shortestDistance = distance
            end
        end
    end
    return closest
end

RunService.RenderStepped:Connect(function()
    if aimbotEnabled then
        local target = getClosestPlayer()
        if target and target.Character and target.Character:FindFirstChild("Head") then
            camera.CFrame = CFrame.new(camera.CFrame.Position, target.Character.Head.Position)
        end
    end
end)

-- Lógica Infinite Jump
UserInputService.JumpRequest:Connect(function()
    if infJumpEnabled then
        local h = player.Character:FindFirstChildOfClass("Humanoid")
        if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)

-- Minimizar
minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    if minimized then
        buttonList.Visible = false
        mainFrame:TweenSize(UDim2.new(0, 220, 0, 40), "Out", "Quad", 0.3, true)
        minBtn.Text = "+"
    else
        mainFrame:TweenSize(UDim2.new(0, 220, 0, 360), "Out", "Quad", 0.3, true)
        task.wait(0.3)
        buttonList.Visible = true
        minBtn.Text = "-"
    end
end)
