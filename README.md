-- LocalScript dentro de StarterPlayerScripts

local player = game.Players.LocalPlayer
local humanoid = player.Character:WaitForChild("Humanoid")

-- Configurações iniciais
local normalWalkSpeed = 16
local normalJumpPower = 50
local boostedWalkSpeed = 50
local boostedJumpPower = 150

local isBoosted = false

-- Criar o botão GUI
local screenGui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))
local button = Instance.new("TextButton")

button.Size = UDim2.new(0, 200, 0, 50)
button.Position = UDim2.new(0.5, -100, 0.9, -25)
button.Text = "Ativar Funções"

button.Parent = screenGui

-- Função para alternar o boost
local function toggleBoost()
    if isBoosted then
        -- Desativar o boost
        humanoid.WalkSpeed = normalWalkSpeed
        humanoid.JumpPower = normalJumpPower
        button.Text = "Ativar Funções"
        isBoosted = false
    else
        -- Ativar o boost
        humanoid.WalkSpeed = boostedWalkSpeed
        humanoid.JumpPower = boostedJumpPower
        button.Text = "Desativar Funções"
        isBoosted = true
    end
end

-- Função para congelar o jogador
local function congelar()
    -- Desativar movimento
    local oldWalkSpeed = humanoid.WalkSpeed
    local oldJumpPower = humanoid.JumpPower
    
    humanoid.WalkSpeed = 0
    humanoid.JumpPower = 0

    -- Efeito visual de congelamento
    local colorEffect = Instance.new("ColorCorrectionEffect")
    colorEffect.Saturation = -1
    colorEffect.Contrast = 1
    colorEffect.Parent = game.Lighting

    -- Duração do congelamento
    task.wait(5) -- 5 segundos congelado

    -- Voltar ao normal
    humanoid.WalkSpeed = oldWalkSpeed
    humanoid.JumpPower = oldJumpPower
    colorEffect:Destroy()
end

-- Função para sair do jogo
local function sairDoJogo()
    player:Kick("Você saiu do jogo!")
end

-- Adicionar funcionalidades ao botão
button.MouseButton1Click:Connect(function()
    toggleBoost()
    congelar()
    -- Para sair do jogo, descomente a linha abaixo e comente as outras se desejar
    -- sairDoJogo()
end)
