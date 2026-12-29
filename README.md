
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local Player = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local old = CoreGui:FindFirstChild("MovementHub")
if old then old:Destroy() end

local GUI = Instance.new("ScreenGui")
GUI.Name = "MovementHub"
GUI.ResetOnSpawn = false
GUI.IgnoreGuiInset = true
GUI.DisplayOrder = 999
GUI.Parent = CoreGui

local Fly = false
local ESP = false
local Invisible = false

local WalkSpeed = 16
local JumpPower = 50
local FlySpeed = 50

local FlyConnection
local BodyVelocity
local BodyGyro

local ESPObjects = {}
local OriginalTransparency = {}

local function Create(class, properties, parent)
    local object = Instance.new(class)
    for key, value in pairs(properties) do
        object[key] = value
    end
    object.Parent = parent
    return object
end

local Main = Create("Frame", {
    Size = UDim2.fromOffset(290, 420),
    Position = UDim2.new(0.5, -145, 0.5, -210),
    BackgroundColor3 = Color3.fromRGB(22, 24, 34),
    BorderSizePixel = 0
}, GUI)

Create("UICorner", {
    CornerRadius = UDim.new(0, 12)
}, Main)

Create("UIStroke", {
    Color = Color3.fromRGB(55, 120, 210),
    Thickness = 1.5
}, Main)

local Header = Create("Frame", {
    Size = UDim2.new(1, 0, 0, 45),
    BackgroundColor3 = Color3.fromRGB(35, 42, 60),
    BorderSizePixel = 0
}, Main)

Create("UICorner", {
    CornerRadius = UDim.new(0, 12)
}, Header)

Create("TextLabel", {
    Size = UDim2.new(1, -60, 1, 0),
    Position = UDim2.fromOffset(12, 0),
    BackgroundTransparency = 1,
    Text = "MOVEMENT HUB",
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold,
    TextSize = 17,
    TextXAlignment = Enum.TextXAlignment.Left
}, Header)

local Minimize = Create("TextButton", {
    Size = UDim2.fromOffset(35, 30),
    Position = UDim2.new(1, -42, 0, 7),
    BackgroundColor3 = Color3.fromRGB(65, 75, 95),
    Text = "-",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 22
}, Header)

Create("UICorner", {
    CornerRadius = UDim.new(0, 7)
}, Minimize)

local Content = Create("ScrollingFrame", {
    Size = UDim2.new(1, 0, 1, -50),
    Position = UDim2.fromOffset(0, 48),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    CanvasSize = UDim2.new(0, 0, 0, 480)
}, Main)

local Layout = Create("UIListLayout", {
    Padding = UDim.new(0, 8),
    HorizontalAlignment = Enum.HorizontalAlignment.Center,
    SortOrder = Enum.SortOrder.LayoutOrder
}, Content)

Create("UIPadding", {
    PaddingTop = UDim.new(0, 8),
    PaddingBottom = UDim.new(0, 10)
}, Content)

local function Label(text)
    return Create("TextLabel", {
        Size = UDim2.new(1, -20, 0, 24),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Color3.fromRGB(120, 185, 255),
        Font = Enum.Font.GothamBold,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left
    }, Content)
end

local function Button(text, color)
    local button = Create("TextButton", {
        Size = UDim2.new(1, -20, 0, 38),
        BackgroundColor3 = color or Color3.fromRGB(43, 53, 75),
        Text = text,
        TextColor3 = Color3.new(1, 1, 1),
        Font = Enum.Font.GothamBold,
        TextSize = 14,
        AutoButtonColor = true
    }, Content)

    Create("UICorner", {
        CornerRadius = UDim.new(0, 7)
    }, button)

    return button
end

local function Input(default)
    local box = Create("TextBox", {
        Size = UDim2.new(1, -20, 0, 35),
        BackgroundColor3 = Color3.fromRGB(40, 45, 60),
        Text = tostring(default),
        TextColor3 = Color3.new(1, 1, 1),
        PlaceholderText = "Digite um valor",
        Font = Enum.Font.Gotham,
        TextSize = 14,
        ClearTextOnFocus = false
    }, Content)

    Create("UICorner", {
        CornerRadius = UDim.new(0, 7)
    }, box)

    return box
end

Label("MOVIMENTAÇÃO")

local WalkInput = Input(16)
local JumpInput = Input(50)

local ApplyButton = Button("APLICAR VELOCIDADE E PULO")
local FlyButton = Button("FLY: OFF", Color3.fromRGB(35, 115, 75))

Label("JOGADORES")

local ESPButton = Button("ESP: OFF")
local DistanceButton = Button("DISTÂNCIA: ON")

Label("APARÊNCIA")

local InvisibleButton = Button("INVISIBILIDADE LOCAL: OFF")

local function UpdateCharacter()
    local character = Player.Character
    if not character then return end

    local humanoid = character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid.WalkSpeed = WalkSpeed
        humanoid.UseJumpPower = true
        humanoid.JumpPower = JumpPower
    end
end

ApplyButton.MouseButton1Click:Connect(function()
    local w = tonumber(WalkInput.Text)
    local j = tonumber(JumpInput.Text)

    if w and w >= 0 and w <= 500 then
        WalkSpeed = w
    end

    if j and j >= 0 and j <= 500 then
        JumpPower = j
    end

    UpdateCharacter()
end)

local function StopFly()
    Fly = false
    FlyButton.Text = "FLY: OFF"
    FlyButton.BackgroundColor3 = Color3.fromRGB(35, 115, 75)

    if FlyConnection then
        FlyConnection:Disconnect()
        FlyConnection = nil
    end

    if BodyVelocity then
        BodyVelocity:Destroy()
        BodyVelocity = nil
    end

    if BodyGyro then
        BodyGyro:Destroy()
        BodyGyro = nil
    end

    local character = Player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid.PlatformStand = false
        humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
    end
end

local function StartFly()
    local character = Player.Character
    if not character then return end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local root = character:FindFirstChild("HumanoidRootPart")

    if not humanoid or not root then return end

    Fly = true
    FlyButton.Text = "FLY: ON"
    FlyButton.BackgroundColor3 = Color3.fromRGB(180, 65, 55)

    humanoid.PlatformStand = true

    BodyVelocity = Instance.new("BodyVelocity")
    BodyVelocity.MaxForce = Vector3.new(100000, 100000, 100000)
    BodyVelocity.Velocity = Vector3.zero
    BodyVelocity.Parent = root

    BodyGyro = Instance.new("BodyGyro")
    BodyGyro.MaxTorque = Vector3.new(100000, 100000, 100000)
    BodyGyro.P = 10000
    BodyGyro.CFrame = root.CFrame
    BodyGyro.Parent = root

    FlyConnection = RunService.RenderStepped:Connect(function()
        if not Fly or not root.Parent then
            StopFly()
            return
        end

        local vertical = 0

        if UIS:IsKeyDown(Enum.KeyCode.Space) then
            vertical = 1
        elseif UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
            vertical = -1
        end

        BodyVelocity.Velocity =
            humanoid.MoveDirection * FlySpeed +
            Vector3.new(0, vertical * FlySpeed, 0)

        BodyGyro.CFrame = Camera.CFrame
    end)
end

FlyButton.MouseButton1Click:Connect(function()
    if Fly then
        StopFly()
    else
        StartFly()
    end
end)

local function ClearESP()
    for player, objects in pairs(ESPObjects) do
        for _, object in pairs(objects) do
            object:Destroy()
        end
    end

    ESPObjects = {}
end

local ShowDistance = true

local function CreateESP(target)
    if target == Player or ESPObjects[target] then return end

    local character = target.Character
    if not character then return end

    local highlight = Instance.new("Highlight")
    highlight.FillColor = Color3.fromRGB(50, 150, 255)
    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
    highlight.FillTransparency = 0.75
    highlight.Adornee = character
    highlight.Parent = GUI

    local billboard = Instance.new("BillboardGui")
    billboard.Size = UDim2.fromOffset(150, 30)
    billboard.StudsOffset = Vector3.new(0, 3.5, 0)
    billboard.AlwaysOnTop = true
    billboard.Adornee = character:FindFirstChild("Head")
    billboard.Parent = GUI

    local text = Instance.new("TextLabel")
    text.Size = UDim2.fromScale(1, 1)
    text.BackgroundTransparency = 1
    text.TextColor3 = Color3.new(1, 1, 1)
    text.TextStrokeTransparency = 0
    text.TextSize = 14
    text.Font = Enum.Font.GothamBold
    text.Parent = billboard

    ESPObjects[target] = {
        highlight,
        billboard,
        text
    }
end

local function UpdateESP()
    if not ESP then return end

    local myCharacter = Player.Character
    local myRoot = myCharacter and myCharacter:FindFirstChild("HumanoidRootPart")

    if not myRoot then return end

    for _, target in pairs(Players:GetPlayers()) do
        if target ~= Player then
            if not ESPObjects[target] then
                CreateESP(target)
            end

            local objects = ESPObjects[target]
            local character = target.Character
            local root = character and character:FindFirstChild("HumanoidRootPart")

            if objects and root then
                local distance = (myRoot.Position - root.Position).Magnitude

                objects[2].Enabled = ShowDistance
                objects[3].Text = ShowDistance and
                    target.Name .. " | " .. math.floor(distance) .. " studs"
                    or target.Name
            end
        end
    end
end

ESPButton.MouseButton1Click:Connect(function()
    ESP = not ESP
    ESPButton.Text = ESP and "ESP: ON" or "ESP: OFF"

    if ESP then
        for _, target in pairs(Players:GetPlayers()) do
            CreateESP(target)
        end
    else
        ClearESP()
    end
end)

DistanceButton.MouseButton1Click:Connect(function()
    ShowDistance = not ShowDistance
    DistanceButton.Text = ShowDistance and "DISTÂNCIA: ON" or "DISTÂNCIA: OFF"
end)

Players.PlayerAdded:Connect(function(target)
    target.CharacterAdded:Connect(function()
        task.wait(1)
        if ESP then
            CreateESP(target)
        end
    end)
end)

Players.PlayerRemoving:Connect(function(target)
    if ESPObjects[target] then
        for _, object in pairs(ESPObjects[target]) do
            object:Destroy()
        end
        ESPObjects[target] = nil
    end
end)

InvisibleButton.MouseButton1Click:Connect(function()
    Invisible = not Invisible
    InvisibleButton.Text = Invisible and
        "INVISIBILIDADE LOCAL: ON" or
        "INVISIBILIDADE LOCAL: OFF"

    local character = Player.Character
    if not character then return end

    for _, object in pairs(character:GetDescendants()) do
        if object:IsA("BasePart") or object:IsA("Decal") then
            if Invisible then
                OriginalTransparency[object] = object.LocalTransparencyModifier
                object.LocalTransparencyModifier = 1
            else
                object.LocalTransparencyModifier = OriginalTransparency[object] or 0
                OriginalTransparency[object] = nil
            end
        end
    end
end)

local Icon = Create("TextButton", {
    Size = UDim2.fromOffset(55, 55),
    Position = UDim2.new(0, 20, 0.5, 0),
    BackgroundColor3 = Color3.fromRGB(40, 110, 195),
    Text = "M",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 25,
    Font = Enum.Font.GothamBold
}, GUI)

Create("UICorner", {
    CornerRadius = UDim.new(1, 0)
}, Icon)

Create("UIStroke", {
    Color = Color3.fromRGB(120, 190, 255),
    Thickness = 2
}, Icon)

local function MakeDraggable(object, callback)
    local dragging = false
    local moved = false
    local startPosition
    local startInput

    object.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            moved = false
            startInput = input.Position
            startPosition = object.Position
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            local delta = input.Position - startInput

            if math.abs(delta.X) > 5 or math.abs(delta.Y) > 5 then
                moved = true
            end

            object.Position = UDim2.new(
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
            if dragging and not moved then
                callback()
            end

            dragging = false
        end
    end)
end

MakeDraggable(Icon, function()
    Main.Visible = true
end)

Minimize.MouseButton1Click:Connect(function()
    Main.Visible = false
end)

RunService.RenderStepped:Connect(UpdateESP)

Player.CharacterAdded:Connect(function()
    StopFly()
    OriginalTransparency = {}
    Invisible = false
    InvisibleButton.Text = "INVISIBILIDADE LOCAL: OFF"

    task.wait(1)
    UpdateCharacter()
end)

Layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    Content.CanvasSize = UDim2.new(0, 0, 0, Layout.AbsoluteContentSize.Y + 20)
end)

UpdateCharacter()

Main.Visible = true
Icon.Visible = true
