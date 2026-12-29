
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "MovementHub"
gui.ResetOnSpawn = false
gui.Parent = game:GetService("CoreGui")

local flying = false
local walkSpeed = 16
local jumpPower = 50
local flySpeed = 50
local flyConnection
local bodyVelocity
local bodyGyro

local function create(class, properties, parent)
    local object = Instance.new(class)
    for property, value in pairs(properties) do
        object[property] = value
    end
    object.Parent = parent
    return object
end

local main = create("Frame", {
    Size = UDim2.new(0, 270, 0, 310),
    Position = UDim2.new(0.5, -135, 0.5, -155),
    BackgroundColor3 = Color3.fromRGB(24, 25, 33),
    BorderSizePixel = 0,
    Visible = true
}, gui)

create("UICorner", {CornerRadius = UDim.new(0, 12)}, main)

local top = create("Frame", {
    Size = UDim2.new(1, 0, 0, 45),
    BackgroundColor3 = Color3.fromRGB(39, 43, 57),
    BorderSizePixel = 0
}, main)

create("UICorner", {CornerRadius = UDim.new(0, 12)}, top)

create("TextLabel", {
    Size = UDim2.new(1, -55, 1, 0),
    Position = UDim2.new(0, 12, 0, 0),
    BackgroundTransparency = 1,
    Text = "MOVEMENT HUB",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 17,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, top)

local minimize = create("TextButton", {
    Size = UDim2.new(0, 35, 0, 30),
    Position = UDim2.new(1, -40, 0, 7),
    BackgroundColor3 = Color3.fromRGB(65, 70, 85),
    Text = "-",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 23,
    Font = Enum.Font.GothamBold
}, top)

create("UICorner", {CornerRadius = UDim.new(0, 7)}, minimize)

local function makeLabel(text, y)
    return create("TextLabel", {
        Size = UDim2.new(1, -24, 0, 25),
        Position = UDim2.new(0, 12, 0, y),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Color3.fromRGB(220, 220, 230),
        TextSize = 14,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left
    }, main)
end

local function makeBox(value, y)
    local box = create("TextBox", {
        Size = UDim2.new(1, -24, 0, 34),
        Position = UDim2.new(0, 12, 0, y),
        BackgroundColor3 = Color3.fromRGB(45, 48, 62),
        TextColor3 = Color3.new(1, 1, 1),
        Text = tostring(value),
        TextSize = 14,
        Font = Enum.Font.Gotham,
        ClearTextOnFocus = false
    }, main)

    create("UICorner", {CornerRadius = UDim.new(0, 7)}, box)
    return box
end

local function makeButton(text, y, color)
    local btn = create("TextButton", {
        Size = UDim2.new(1, -24, 0, 38),
        Position = UDim2.new(0, 12, 0, y),
        BackgroundColor3 = color,
        Text = text,
        TextColor3 = Color3.new(1, 1, 1),
        TextSize = 14,
        Font = Enum.Font.GothamBold
    }, main)

    create("UICorner", {CornerRadius = UDim.new(0, 7)}, btn)
    return btn
end

makeLabel("Velocidade de caminhada", 55)
local walkBox = makeBox(16, 80)

makeLabel("Altura do pulo", 122)
local jumpBox = makeBox(50, 147)

local applyButton = makeButton(
    "APLICAR CONFIGURAÇÕES",
    192,
    Color3.fromRGB(40, 105, 185)
)

local flyButton = makeButton(
    "VOAR: OFF",
    242,
    Color3.fromRGB(40, 135, 85)
)

local function updateCharacter()
    local character = player.Character
    if not character then return end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.WalkSpeed = walkSpeed
        humanoid.UseJumpPower = true
        humanoid.JumpPower = jumpPower
    end
end

applyButton.MouseButton1Click:Connect(function()
    local newWalk = tonumber(walkBox.Text)
    local newJump = tonumber(jumpBox.Text)

    if newWalk and newWalk >= 0 and newWalk <= 500 then
        walkSpeed = newWalk
    end

    if newJump and newJump >= 0 and newJump <= 500 then
        jumpPower = newJump
    end

    updateCharacter()
end)

local function stopFlying()
    flying = false
    flyButton.Text = "VOAR: OFF"
    flyButton.BackgroundColor3 = Color3.fromRGB(40, 135, 85)

    if flyConnection then
        flyConnection:Disconnect()
        flyConnection = nil
    end

    if bodyVelocity then
        bodyVelocity:Destroy()
        bodyVelocity = nil
    end

    if bodyGyro then
        bodyGyro:Destroy()
        bodyGyro = nil
    end

    local character = player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")

    if humanoid then
        humanoid.PlatformStand = false
        humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
    end
end

local function startFlying()
    local character = player.Character
    if not character then return end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    local root = character:FindFirstChild("HumanoidRootPart")

    if not humanoid or not root then return end

    flying = true
    flyButton.Text = "VOAR: ON"
    flyButton.BackgroundColor3 = Color3.fromRGB(190, 65, 55)

    humanoid.PlatformStand = true

    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(100000, 100000, 100000)
    bodyVelocity.Velocity = Vector3.zero
    bodyVelocity.Parent = root

    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(100000, 100000, 100000)
    bodyGyro.P = 10000
    bodyGyro.CFrame = root.CFrame
    bodyGyro.Parent = root

    flyConnection = RunService.RenderStepped:Connect(function()
        if not flying or not root.Parent then
            stopFlying()
            return
        end

        local direction = humanoid.MoveDirection
        local vertical = 0

        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
            vertical = 1
        elseif UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
            vertical = -1
        end

        bodyVelocity.Velocity =
            direction * flySpeed + Vector3.new(0, vertical * flySpeed, 0)

        bodyGyro.CFrame = workspace.CurrentCamera.CFrame
    end)
end

flyButton.MouseButton1Click:Connect(function()
    if flying then
        stopFlying()
    else
        startFlying()
    end
end)

local floatingIcon = create("TextButton", {
    Name = "FloatingIcon",
    Size = UDim2.new(0, 55, 0, 55),
    Position = UDim2.new(0, 20, 0.5, 0),
    BackgroundColor3 = Color3.fromRGB(40, 110, 195),
    Text = "M",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 25,
    Font = Enum.Font.GothamBold,
    Visible = true
}, gui)

create("UICorner", {CornerRadius = UDim.new(1, 0)}, floatingIcon)

create("UIStroke", {
    Color = Color3.fromRGB(120, 190, 255),
    Thickness = 2
}, floatingIcon)

local dragging = false
local moved = false
local dragStart
local startPosition
local activeInput

floatingIcon.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or
       input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        moved = false
        dragStart = input.Position
        startPosition = floatingIcon.Position
        activeInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if not dragging then return end

    if input.UserInputType == Enum.UserInputType.MouseMovement or
       input.UserInputType == Enum.UserInputType.Touch then

        local delta = input.Position - dragStart

        if math.abs(delta.X) > 5 or math.abs(delta.Y) > 5 then
            moved = true
        end

        floatingIcon.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or
       input.UserInputType == Enum.UserInputType.Touch then

        if dragging and not moved then
            main.Visible = true
        end

        dragging = false
        activeInput = nil
    end
end)

minimize.MouseButton1Click:Connect(function()
    main.Visible = false
end)

player.CharacterAdded:Connect(function()
    stopFlying()
    task.wait(0.5)
    updateCharacter()
end)

updateCharacter()
