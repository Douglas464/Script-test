--[[
    DRIVING EMPIRE SPEED CONTROL
    Executor: Delta
    Autor: Script personalizado
    Funcionalidades:
      - Campo numérico de velocidade
      - Botão APPLY
      - Botão RESET
      - Slider de ajuste
      - Indicador de velocidade atual
      - Toggle ON/OFF
      - Identificação automática do veículo
--]]

-- ============================================================
-- SERVIÇOS
-- ============================================================
local Players           = game:GetService("Players")
local RunService        = game:GetService("RunService")
local UserInputService  = game:GetService("UserInputService")
local CoreGui           = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer

-- ============================================================
-- CONFIGURAÇÕES
-- ============================================================
local CONFIG = {
    NOME_UI        = "Driving Empire Speed Control",
    VERSAO         = "1.0.0",
    VELOCIDADE_MIN = 0,
    VELOCIDADE_MAX = 500,
    VELOCIDADE_PADRAO = 100,
    COR_FUNDO      = Color3.fromRGB(18, 18, 24),
    COR_PAINEL     = Color3.fromRGB(28, 28, 36),
    COR_ACCENT     = Color3.fromRGB(0, 170, 255),
    COR_TEXTO      = Color3.fromRGB(240, 240, 240),
    COR_SUBTEXTO   = Color3.fromRGB(160, 160, 170),
    COR_SUCESSO    = Color3.fromRGB(0, 200, 120),
    COR_ERRO       = Color3.fromRGB(230, 60, 60),
}

-- ============================================================
-- ESTADO
-- ============================================================
local Estado = {
    ativo           = false,
    velocidadeAlvo  = CONFIG.VELOCIDADE_PADRAO,
    veiculoAtual    = nil,
    conexaoLoop     = nil,
    veiculoOriginal = {}, -- guarda propriedades originais
}

-- ============================================================
-- UTILITÁRIOS
-- ============================================================
local function log(msg)
    print("[SpeedControl] " .. tostring(msg))
end

local function arredondar(n)
    return math.floor(n + 0.5)
end

local function clamp(v, min, max)
    if v < min then return min end
    if v > max then return max end
    return v
end

-- ============================================================
-- IDENTIFICAÇÃO AUTOMÁTICA DO VEÍCULO
-- ============================================================
-- Estratégia: procura o assento (VehicleSeat / Seat) em que o
-- personagem está sentado e sobe na hierarquia até encontrar o
-- modelo do veículo.
local function obterVeiculoDoJogador()
    local personagem = LocalPlayer.Character
    if not personagem then return nil end

    local humanoide = personagem:FindFirstChildOfClass("Humanoid")
    if not humanoide then return nil end

    local assento = humanoide.SeatPart
    if not assento then return nil end

    -- Sobe na hierarquia procurando um Model que contenha o assento
    local atual = assento
    while atual and atual ~= workspace do
        if atual:IsA("Model") then
            -- Verifica se o model tem partes de veículo
            local temMotor = atual:FindFirstChild("Engine", true)
                or atual:FindFirstChild("Chassis", true)
                or atual:FindFirstChild("Body", true)
            if temMotor or atual:FindFirstChildWhichIsA("VehicleSeat", true) then
                return atual
            end
        end
        atual = atual.Parent
    end

    -- Fallback: retorna o model pai mais próximo do assento
    local pai = assento.Parent
    while pai and pai ~= workspace do
        if pai:IsA("Model") then
            return pai
        end
        pai = pai.Parent
    end

    return nil
end

-- ============================================================
-- CONTROLE DE VELOCIDADE
-- ============================================================
local function guardarOriginal(veiculo)
    if not veiculo then return end
    if Estado.veiculoOriginal[veiculo] then return end

    Estado.veiculoOriginal[veiculo] = {
        -- Guarda propriedades relevantes do veículo
        maxSpeed = veiculo:GetAttribute("MaxSpeed"),
    }
end

local function restaurarOriginal(veiculo)
    if not veiculo then return end
    local dados = Estado.veiculoOriginal[veiculo]
    if not dados then return end

    -- Restaura atributos e propriedades
    if dados.maxSpeed ~= nil then
        pcall(function()
            veiculo:SetAttribute("MaxSpeed", dados.maxSpeed)
        end)
    end

    -- Restaura velocidade dos corpos físicos
    for _, desc in ipairs(veiculo:GetDescendants()) do
        if desc:IsA("BodyVelocity") then
            desc.Velocity = Vector3.new(0, 0, 0)
            desc.MaxForce = Vector3.new(0, 0, 0)
        end
    end

    Estado.veiculoOriginal[veiculo] = nil
end

local function aplicarVelocidade(veiculo, alvo)
    if not veiculo then return false end

    local sucesso = false
    local alvoVec = Vector3.new(0, 0, alvo)

    -- 1) Tenta atributos comuns usados no Driving Empire
    for _, attr in ipairs({
        "MaxSpeed", "Speed", "TopSpeed", "TargetSpeed", "DriveSpeed"
    }) do
        if veiculo:GetAttribute(attr) ~= nil then
            pcall(function()
                veiculo:SetAttribute(attr, alvo)
            end)
            sucesso = true
        end
    end

    -- 2) Ajusta BodyVelocity existentes
    for _, desc in ipairs(veiculo:GetDescendants()) do
        if desc:IsA("BodyVelocity") then
            pcall(function()
                desc.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
                desc.Velocity = desc.Velocity.Magnitude > 0
                    and desc.Velocity.Unit * alvo
                    or alvoVec
            end)
            sucesso = true
        elseif desc:IsA("LinearVelocity") then
            pcall(function()
                desc.MaxForce = math.huge
                desc.VectorVelocity = alvoVec
            end)
            sucesso = true
        end
    end

    -- 3) Tenta aplicar na força motriz do veículo (se existir)
    local function aplicarMotor(inst)
        if not inst then return false end
        local ok = false
        for _, prop in ipairs({
            "MaxSpeed", "Speed", "TopSpeed", "MaxTorque", "MotorSpeed"
        }) do
            pcall(function()
                if inst[prop] ~= nil then
                    inst[prop] = alvo
                    ok = true
                end
            end)
        end
        return ok
    end

    for _, nome in ipairs({
        "Engine", "Motor", "Chassis", "Drive", "Wheels",
        "Body", "Vehicle", "SpeedController"
    }) do
        local filho = veiculo:FindFirstChild(nome, true)
        if filho then
            if aplicarMotor(filho) then sucesso = true end
        end
    end

    return sucesso
end

-- ============================================================
-- LOOP DE CONTROLE
-- ============================================================
local function iniciarLoop()
    if Estado.conexaoLoop then return end

    Estado.conexaoLoop = RunService.Heartbeat:Connect(function()
        if not Estado.ativo then return end

        local veiculo = Estado.veiculoAtual or obterVeiculoDoJogador()
        if not veiculo then return end

        if Estado.veiculoAtual ~= veiculo then
            Estado.veiculoAtual = veiculo
            guardarOriginal(veiculo)
        end

        aplicarVelocidade(veiculo, Estado.velocidadeAlvo)
    end)
end

local function pararLoop()
    if Estado.conexaoLoop then
        Estado.conexaoLoop:Disconnect()
        Estado.conexaoLoop = nil
    end
end

-- ============================================================
-- INTERFACE GRÁFICA
-- ============================================================
local function criarUI()
    -- Remove UI anterior
    local nomeUI = CONFIG.NOME_UI
    local existente = CoreGui:FindFirstChild(nomeUI)
    if existente then existente:Destroy() end

    -- ScreenGui
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = nomeUI
    screenGui.ResetOnSpawn = false
    screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screenGui.Parent = CoreGui

    -- Frame principal
    local frame = Instance.new("Frame")
    frame.Name = "PainelPrincipal"
    frame.Size = UDim2.new(0, 340, 0, 440)
    frame.Position = UDim2.new(0.5, -170, 0.5, -220)
    frame.BackgroundColor3 = CONFIG.COR_FUNDO
    frame.BorderSizePixel = 0
    frame.Active = true
    frame.Draggable = true
    frame.Parent = screenGui

    -- Cantos arredondados
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = frame

    -- Borda
    local stroke = Instance.new("UIStroke")
    stroke.Color = CONFIG.COR_ACCENT
    stroke.Thickness = 1.5
    stroke.Transparency = 0.4
    stroke.Parent = frame

    -- ===== CABEÇALHO =====
    local header = Instance.new("Frame")
    header.Name = "Cabecalho"
    header.Size = UDim2.new(1, 0, 0, 48)
    header.BackgroundColor3 = CONFIG.COR_PAINEL
    header.BorderSizePixel = 0
    header.Parent = frame

    local cornerHeader = Instance.new("UICorner")
    cornerHeader.CornerRadius = UDim.new(0, 12)
    cornerHeader.Parent = header

    -- Título
    local titulo = Instance.new("TextLabel")
    titulo.Name = "Titulo"
    titulo.Size = UDim2.new(1, -70, 1, 0)
    titulo.Position = UDim2.new(0, 16, 0, 0)
    titulo.BackgroundTransparency = 1
    titulo.Text = "🚗 SPEED CONTROL"
    titulo.TextColor3 = CONFIG.COR_TEXTO
    titulo.TextSize = 18
    titulo.Font = Enum.Font.GothamBold
    titulo.TextXAlignment = Enum.TextXAlignment.Left
    titulo.Parent = header

    -- Subtítulo
    local subtitulo = Instance.new("TextLabel")
    subtitulo.Name = "Subtitulo"
    subtitulo.Size = UDim2.new(1, -70, 0, 16)
    subtitulo.Position = UDim2.new(0, 16, 0, 28)
    subtitulo.BackgroundTransparency = 1
    subtitulo.Text = CONFIG.NOME_UI .. " v" .. CONFIG.VERSAO
    subtitulo.TextColor3 = CONFIG.COR_SUBTEXTO
    subtitulo.TextSize = 10
    subtitulo.Font = Enum.Font.Gotham
    subtitulo.TextXAlignment = Enum.TextXAlignment.Left
    subtitulo.Parent = header

    -- Botão fechar
    local btnFechar = Instance.new("TextButton")
    btnFechar.Name = "BtnFechar"
    btnFechar.Size = UDim2.new(0, 30, 0, 30)
    btnFechar.Position = UDim2.new(1, -40, 0, 9)
    btnFechar.BackgroundColor3 = Color3.fromRGB(60, 60, 75)
    btnFechar.Text = "✕"
    btnFechar.TextColor3 = CONFIG.COR_TEXTO
    btnFechar.TextSize = 14
    btnFechar.Font = Enum.Font.GothamBold
    btnFechar.Parent = header

    local cornerFechar = Instance.new("UICorner")
    cornerFechar.CornerRadius = UDim.new(0, 6)
    cornerFechar.Parent = btnFechar

    btnFechar.MouseButton1Click:Connect(function()
        screenGui:Destroy()
    end)

    -- ===== INDICADOR DE VELOCIDADE ATUAL =====
    local indicadorBox = Instance.new("Frame")
    indicadorBox.Name = "IndicadorBox"
    indicadorBox.Size = UDim2.new(1, -32, 0, 70)
    indicadorBox.Position = UDim2.new(0, 16, 0, 64)
    indicadorBox.BackgroundColor3 = CONFIG.COR_PAINEL
    indicadorBox.BorderSizePixel = 0
    indicadorBox.Parent = frame

    local cornerInd = Instance.new("UICorner")
    cornerInd.CornerRadius = UDim.new(0, 8)
    cornerInd.Parent = indicadorBox

    local labelInd = Instance.new("TextLabel")
    labelInd.Name = "Label"
    labelInd.Size = UDim2.new(1, 0, 0, 20)
    labelInd.Position = UDim2.new(0, 0, 0, 8)
    labelInd.BackgroundTransparency = 1
    labelInd.Text = "VELOCIDADE ATUAL"
    labelInd.TextColor3 = CONFIG.COR_SUBTEXTO
    labelInd.TextSize = 10
    labelInd.Font = Enum.Font.GothamBold
    labelInd.Parent = indicadorBox

    local valorInd = Instance.new("TextLabel")
    valorInd.Name = "Valor"
    valorInd.Size = UDim2.new(1, 0, 0, 32)
    valorInd.Position = UDim2.new(0, 0, 0, 26)
    valorInd.BackgroundTransparency = 1
    valorInd.Text = "0"
    valorInd.TextColor3 = CONFIG.COR_ACCENT
    valorInd.TextSize = 28
    valorInd.Font = Enum.Font.GothamBold
    valorInd.Parent = indicadorBox

    -- ===== TOGGLE ON/OFF =====
    local toggleBox = Instance.new("Frame")
    toggleBox.Name = "ToggleBox"
    toggleBox.Size = UDim2.new(1, -32, 0, 40)
    toggleBox.Position = UDim2.new(0, 16, 0, 144)
    toggleBox.BackgroundColor3 = CONFIG.COR_PAINEL
    toggleBox.BorderSizePixel = 0
    toggleBox.Parent = frame

    local cornerTog = Instance.new("UICorner")
    cornerTog.CornerRadius = UDim.new(0, 8)
    cornerTog.Parent = toggleBox

    local labelTog = Instance.new("TextLabel")
    labelTog.Name = "Label"
    labelTog.Size = UDim2.new(1, -70, 1, 0)
    labelTog.Position = UDim2.new(0, 12, 0, 0)
    labelTog.BackgroundTransparency = 1
    labelTog.Text = "Controle Ativo"
    labelTog.TextColor3 = CONFIG.COR_TEXTO
    labelTog.TextSize = 14
    labelTog.Font = Enum.Font.Gotham
    labelTog.TextXAlignment = Enum.TextXAlignment.Left
    labelTog.Parent = toggleBox

    -- Switch (fundo)
    local switchBg = Instance.new("Frame")
    switchBg.Name = "SwitchBg"
    switchBg.Size = UDim2.new(0, 46, 0, 24)
    switchBg.Position = UDim2.new(1, -58, 0.5, -12)
    switchBg.BackgroundColor3 = Color3.fromRGB(70, 70, 85)
    switchBg.BorderSizePixel = 0
    switchBg.Parent = toggleBox

    local cornerSw = Instance.new("UICorner")
    cornerSw.CornerRadius = UDim.new(1, 0)
    cornerSw.Parent = switchBg

    -- Switch (bolinha)
    local switchKnob = Instance.new("Frame")
    switchKnob.Name = "Knob"
    switchKnob.Size = UDim2.new(0, 18, 0, 18)
    switchKnob.Position = UDim2.new(0, 3, 0.5, -9)
    switchKnob.BackgroundColor3 = CONFIG.COR_TEXTO
    switchKnob.BorderSizePixel = 0
    switchKnob.Parent = switchBg

    local cornerKnob = Instance.new("UICorner")
    cornerKnob.CornerRadius = UDim.new(1, 0)
    cornerKnob.Parent = switchKnob

    local switchBtn = Instance.new("TextButton")
    switchBtn.Name = "SwitchBtn"
    switchBtn.Size = UDim2.new(1, 0, 1, 0)
    switchBtn.BackgroundTransparency = 1
    switchBtn.Text = ""
    switchBtn.Parent = switchBg

    -- ===== CAMPO NUMÉRICO =====
    local inputBox = Instance.new("Frame")
    inputBox.Name = "InputBox"
    inputBox.Size = UDim2.new(1, -32, 0, 44)
    inputBox.Position = UDim2.new(0, 16, 0, 196)
    inputBox.BackgroundColor3 = CONFIG.COR_PAINEL
    inputBox.BorderSizePixel = 0
    inputBox.Parent = frame

    local cornerInp = Instance.new("UICorner")
    cornerInp.CornerRadius = UDim.new(0, 8)
    cornerInp.Parent = inputBox

    local labelInp = Instance.new("TextLabel")
    labelInp.Name = "Label"
    labelInp.Size = UDim2.new(0, 90, 1, 0)
    labelInp.Position = UDim2.new(0, 12, 0, 0)
    labelInp.BackgroundTransparency = 1
    labelInp.Text = "Velocidade:"
    labelInp.TextColor3 = CONFIG.COR_SUBTEXTO
    labelInp.TextSize = 12
    labelInp.Font = Enum.Font.Gotham
    labelInp.TextXAlignment = Enum.TextXAlignment.Left
    labelInp.Parent = inputBox

    local textBox = Instance.new("TextBox")
    textBox.Name = "TextBox"
    textBox.Size = UDim2.new(1, -130, 0, 30)
    textBox.Position = UDim2.new(0, 100, 0.5, -15)
    textBox.BackgroundColor3 = Color3.fromRGB(45, 45, 58)
    textBox.Text = tostring(CONFIG.VELOCIDADE_PADRAO)
    textBox.TextColor3 = CONFIG.COR_TEXTO
    textBox.TextSize = 16
    textBox.Font = Enum.Font.GothamBold
    textBox.PlaceholderText = "Ex: 150"
    textBox.ClearTextOnFocus = false
    textBox.Parent = inputBox

    local cornerTxt = Instance.new("UICorner")
    cornerTxt.CornerRadius = UDim.new(0, 6)
    cornerTxt.Parent = textBox

    -- ===== SLIDER =====
    local sliderBox = Instance.new("Frame")
    sliderBox.Name = "SliderBox"
    sliderBox.Size = UDim2.new(1, -32, 0, 60)
    sliderBox.Position = UDim2.new(0, 16, 0, 252)
    sliderBox.BackgroundColor3 = CONFIG.COR_PAINEL
    sliderBox.BorderSizePixel = 0
    sliderBox.Parent = frame

    local cornerSld = Instance.new("UICorner")
    cornerSld.CornerRadius = UDim.new(0, 8)
    cornerSld.Parent = sliderBox

    local labelSld = Instance.new("TextLabel")
    labelSld.Name = "Label"
    labelSld.Size = UDim2.new(1, -24, 0, 18)
    labelSld.Position = UDim2.new(0, 12, 0, 4)
    labelSld.BackgroundTransparency = 1
    labelSld.Text = "Ajuste Rápido"
    labelSld.TextColor3 = CONFIG.COR_SUBTEXTO
    labelSld.TextSize = 11
    labelSld.Font = Enum.Font.GothamBold
    labelSld.TextXAlignment = Enum.TextXAlignment.Left
    labelSld.Parent = sliderBox

    local valorSld = Instance.new("TextLabel")
    valorSld.Name = "ValorSld"
    valorSld.Size = UDim2.new(0, 60, 0, 18)
    valorSld.Position = UDim2.new(1, -72, 0, 4)
    valorSld.BackgroundTransparency = 1
    valorSld.Text = tostring(CONFIG.VELOCIDADE_PADRAO)
    valorSld.TextColor3 = CONFIG.COR_ACCENT
    valorSld.TextSize = 12
    valorSld.Font = Enum.Font.GothamBold
    valorSld.TextXAlignment = Enum.TextXAlignment.Right
    valorSld.Parent = sliderBox

    local track = Instance.new("Frame")
    track.Name = "Track"
    track.Size = UDim2.new(1, -24, 0, 6)
    track.Position = UDim2.new(0, 12, 0, 34)
    track.BackgroundColor3 = Color3.fromRGB(55, 55, 70)
    track.BorderSizePixel = 0
    track.Parent = sliderBox

    local cornerTrack = Instance.new("UICorner")
    cornerTrack.CornerRadius = UDim.new(1, 0)
    cornerTrack.Parent = track

    local fill = Instance.new("Frame")
    fill.Name = "Fill"
    fill.Size = UDim2.new(0.2, 0, 1, 0)
    fill.BackgroundColor3 = CONFIG.COR_ACCENT
    fill.BorderSizePixel = 0
    fill.Parent = track

    local cornerFill = Instance.new("UICorner")
    cornerFill.CornerRadius = UDim.new(1, 0)
    cornerFill.Parent = fill

    local knob = Instance.new("Frame")
    knob.Name = "Knob"
    knob.Size = UDim2.new(0, 16, 0, 16)
    knob.Position = UDim2.new(0.2, -8, 0.5, -8)
    knob.BackgroundColor3 = CONFIG.COR_TEXTO
    knob.BorderSizePixel = 0
    knob.Parent = track

    local cornerKnobSld = Instance.new("UICorner")
    cornerKnobSld.CornerRadius = UDim.new(1, 0)
    cornerKnobSld.Parent = knob

    -- ===== BOTÕES =====
    local botoesBox = Instance.new("Frame")
    botoesBox.Name = "BotoesBox"
    botoesBox.Size = UDim2.new(1, -32, 0, 44)
    botoesBox.Position = UDim2.new(0, 16, 0, 324)
    botoesBox.BackgroundTransparency = 1
    botoesBox.Parent = frame

    local layout = Instance.new("UIListLayout")
    layout.FillDirection = Enum.FillDirection.Horizontal
    layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    layout.VerticalAlignment = Enum.VerticalAlignment.Center
    layout.Padding = UDim.new(0, 12)
    layout.Parent = botoesBox

    -- Botão APPLY
    local btnApply = Instance.new("TextButton")
    btnApply.Name = "BtnApply"
    btnApply.Size = UDim2.new(0.5, -6, 1, 0)
    btnApply.BackgroundColor3 = CONFIG.COR_ACCENT
    btnApply.Text = "APPLY"
    btnApply.TextColor3 = Color3.fromRGB(255, 255, 255)
    btnApply.TextSize = 14
    btnApply.Font = Enum.Font.GothamBold
    btnApply.Parent = botoesBox

    local cornerApply = Instance.new("UICorner")
    cornerApply.CornerRadius = UDim.new(0, 8)
    cornerApply.Parent = btnApply

    -- Botão RESET
    local btnReset = Instance.new("TextButton")
    btnReset.Name = "BtnReset"
    btnReset.Size = UDim2.new(0.5, -6, 1, 0)
    btnReset.BackgroundColor3 = Color3.fromRGB(70, 70, 85)
    btnReset.Text = "RESET"
    btnReset.TextColor3 = CONFIG.COR_TEXTO
    btnReset.TextSize = 14
    btnReset.Font = Enum.Font.GothamBold
    btnReset.Parent = botoesBox

    local cornerReset = Instance.new("UICorner")
    cornerReset.CornerRadius = UDim.new(0, 8)
    cornerReset.Parent = btnReset

    -- ===== STATUS =====
    local status = Instance.new("TextLabel")
    status.Name = "Status"
    status.Size = UDim2.new(1, -32, 0, 20)
    status.Position = UDim2.new(0, 16, 1, -34)
    status.BackgroundTransparency = 1
    status.Text = "Desativado"
    status.TextColor3 = CONFIG.COR_SUBTEXTO
    status.TextSize = 11
    status.Font = Enum.Font.Gotham
    status.TextXAlignment = Enum.TextXAlignment.Left
    status.Parent = frame

    -- ============================================================
    -- LÓGICA DE UI
    -- ============================================================
    local function atualizarStatus(msg, cor)
        status.Text = msg
        status.TextColor3 = cor or CONFIG.COR_SUBTEXTO
    end

    local function atualizarIndicadorVelocidade()
        local personagem = LocalPlayer.Character
        if not personagem then return end
        local humanoide = personagem:FindFirstChildOfClass("Humanoid")
        if not humanoide then return end
        local vel = humanoide.RootPart and humanoide.RootPart.Velocity.Magnitude or 0
        valorInd.Text = tostring(arredondar(vel))
    end

    -- Atualiza indicador de velocidade periodicamente
    RunService.Heartbeat:Connect(function()
        if not screenGui.Parent then return end
        atualizarIndicadorVelocidade()
    end)

    -- Toggle ON/OFF
    local function setToggle(ativo)
        Estado.ativo = ativo
        if ativo then
            switchBg.BackgroundColor3 = CONFIG.COR_SUCESSO
            switchKnob.Position = UDim2.new(1, -21, 0.5, -9)
            atualizarStatus("Controle ATIVO", CONFIG.COR_SUCESSO)
            iniciarLoop()
        else
            switchBg.BackgroundColor3 = Color3.fromRGB(70, 70, 85)
            switchKnob.Position = UDim2.new(0, 3, 0.5, -9)
            atualizarStatus("Controle DESATIVADO", CONFIG.COR_SUBTEXTO)
            pararLoop()
            if Estado.veiculoAtual then
                restaurarOriginal(Estado.veiculoAtual)
            end
        end
    end

    switchBtn.MouseButton1Click:Connect(function()
        setToggle(not Estado.ativo)
    end)

    -- Slider interativo
    local function atualizarSlider(percentual)
        percentual = clamp(percentual, 0, 1)
        local valor = arredondar(
            CONFIG.VELOCIDADE_MIN
            + (CONFIG.VELOCIDADE_MAX - CONFIG.VELOCIDADE_MIN) * percentual
        )
        Estado.velocidadeAlvo = valor
        textBox.Text = tostring(valor)
        valorSld.Text = tostring(valor)
        fill.Size = UDim2.new(percentual, 0, 1, 0)
        knob.Position = UDim2.new(percentual, -8, 0.5, -8)
    end

    local arrastando = false

    local function posicaoParaPercentual(posX)
        local trackPos = track.AbsolutePosition.X
        local trackSize = track.AbsoluteSize.X
        if trackSize <= 0 then return 0 end
        return clamp((posX - trackPos) / trackSize, 0, 1)
    end

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            arrastando = true
            atualizarSlider(posicaoParaPercentual(input.Position.X))
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if arrastando and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            atualizarSlider(posicaoParaPercentual(input.Position.X))
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            arrastando = false
        end
    end)

    -- Campo numérico
    textBox.FocusLost:Connect(function()
        local n = tonumber(textBox.Text)
        if n then
            n = clamp(arredondar(n), CONFIG.VELOCIDADE_MIN, CONFIG.VELOCIDADE_MAX)
            Estado.velocidadeAlvo = n
            textBox.Text = tostring(n)
            valorSld.Text = tostring(n)
            local pct = (n - CONFIG.VELOCIDADE_MIN)
                / (CONFIG.VELOCIDADE_MAX - CONFIG.VELOCIDADE_MIN)
            fill.Size = UDim2.new(pct, 0, 1, 0)
            knob.Position = UDim2.new(pct, -8, 0.5, -8)
        else
            textBox.Text = tostring(Estado.velocidadeAlvo)
        end
    end)

    -- Botão APPLY
    btnApply.MouseButton1Click:Connect(function()
        local n = tonumber(textBox.Text)
        if not n then
            atualizarStatus("⚠ Valor inválido", CONFIG.COR_ERRO)
            return
        end
        n = clamp(arredondar(n), CONFIG.VELOCIDADE_MIN, CONFIG.VELOCIDADE_MAX)
        Estado.velocidadeAlvo = n
        textBox.Text = tostring(n)

        local veiculo = obterVeiculoDoJogador()
        if not veiculo then
            atualizarStatus("⚠ Nenhum veículo detectado", CONFIG.COR_ERRO)
            return
        end

        Estado.veiculoAtual = veiculo
        guardarOriginal(veiculo)

        local ok = aplicarVelocidade(veiculo, n)
        if ok then
            atualizarStatus(
                "✓ Aplicado: " .. n .. " (" .. veiculo.Name .. ")",
                CONFIG.COR_SUCESSO
            )
        else
            atualizarStatus(
                "⚠ Veículo não suporta ajuste direto",
                CONFIG.COR_ERRO
            )
        end

        -- Se o controle estiver ativo, garante que o loop está rodando
        if Estado.ativo then
            iniciarLoop()
        end
    end)

    -- Botão RESET
    btnReset.MouseButton1Click:Connect(function()
        local veiculo = Estado.veiculoAtual or obterVeiculoDoJogador()
        if veiculo then
            restaurarOriginal(veiculo)
        end

        Estado.velocidadeAlvo = CONFIG.VELOCIDADE_PADRAO
        textBox.Text = tostring(CONFIG.VELOCIDADE_PADRAO)
        valorSld.Text = tostring(CONFIG.VELOCIDADE_PADRAO)

        local pct = (CONFIG.VELOCIDADE_PADRAO - CONFIG.VELOCIDADE_MIN)
            / (CONFIG.VELOCIDADE_MAX - CONFIG.VELOCIDADE_MIN)
        fill.Size = UDim2.new(pct, 0, 1, 0)
        knob.Position = UDim2.new(pct, -8, 0.5, -8)

        atualizarStatus("↺ Velocidade restaurada", CONFIG.COR_TEXTO)
    end)

    -- Inicializa valores
    atualizarSlider(
        (CONFIG.VELOCIDADE_PADRAO - CONFIG.VELOCIDADE_MIN)
        / (CONFIG.VELOCIDADE_MAX - CONFIG.VELOCIDADE_MIN)
    )

    log("Interface criada com sucesso.")
    return screenGui
end

-- ============================================================
-- INICIALIZAÇÃO
-- ============================================================
local function main()
    log("Iniciando " .. CONFIG.NOME_UI .. " v" .. CONFIG.VERSAO)
    local ok, err = pcall(criarUI)
    if not ok then
        warn("[SpeedControl] Erro ao criar UI: " .. tostring(err))
    end
end

main()

-- ============================================================
-- LIMPEZA AO SAIR
-- ============================================================
Players.LocalPlayer.AncestryChanged:Connect(function(_, parent)
    if not parent then
        pararLoop()
        local ui = CoreGui:FindFirstChild(CONFIG.NOME_UI)
        if ui then ui:Destroy() end
    end
end)
