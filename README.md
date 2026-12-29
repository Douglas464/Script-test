
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer

local old = CoreGui:FindFirstChild("MovementHub")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "MovementHub"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999
gui.Parent = CoreGui

local flying = false
local walkSpeed = 16
local jumpPower = 50
local flySpeed = 50
local flyConnection
local bodyVelocity
local bodyGyro

local function create(class, props, parent)
    local obj = Instance.new(class)
    for k, v in pairs(props) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local main = create("Frame", {
    Size = UDim2.fromOffset(270, 310),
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
    Position = UDim2.fromOffset(12, 0),
    BackgroundTransparency = 1,
    Text = "MOVEMENT HUB",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 17,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left
}, top)

local minimize = create("TextButton", {
    Size = UDim2.fromOffset(35, 30),
    Position = UDim2.new(1, -40, 0, 7),
    BackgroundColor3 = Color3.fromRGB(65, 70, 85),
    Text = "-",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 23
}, top)

create("UICorner", {CornerRadius = UDim.new(0, 7)}, minimize)

local function makeLabel(text, y)
    return create("TextLabel", {
        Size = UDim2.new(1, -24, 0, 25),
        Position = UDim2.fromOffset(12, y),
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
        Position = UDim2.fromOffset(12, y),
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
        Position = UDim2.fromOffset(12, y),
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
    local w = tonumber(walkBox.Text)
    local j = tonumber(jumpBox.Text)

    if w and w >= 0 and w <= 500 then
        walkSpeed = w
    end

    if j and j >= 0 and j <= 500 then
        jumpPower = j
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

        local vertical = 0

        if UIS:IsKeyDown(Enum.KeyCode.Space) then
            vertical = 1
        elseif UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
            vertical = -1
        end

        bodyVelocity.Velocity =
            humanoid.MoveDirection * flySpeed +
            Vector3.new(0, vertical * flySpeed, 0)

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

local icon = create("TextButton", {
    Name = "FloatingIcon",
    Size = UDim2.fromOffset(55, 55),
    Position = UDim2.new(0, 20, 0.5, 0),
    BackgroundColor3 = Color3.fromRGB(40, 110, 195),
    Text = "M",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 25,
    Font = Enum.Font.GothamBold
}, gui)

create("UICorner", {CornerRadius = UDim.new(1, 0)}, icon)

create("UIStroke", {
    Color = Color3.fromRGB(120, 190, 255),
    Thickness = 2
}, icon)

local function makeDraggable(object, onClick)
    local dragging = false
    local moved = false
    local start
    local original

    object.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            moved = false
            start = input.Position
            original = object.Position
        end
    end)

    UIS.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            local delta = input.Position - start

            if math.abs(delta.X) > 5 or math.abs(delta.Y) > 5 then
                moved = true
            end

            object.Position = UDim2.new(
                original.X.Scale,
                original.X.Offset + delta.X,
                original.Y.Scale,
                original.Y.Offset + delta.Y
            )
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            if dragging and not moved then
                onClick()
            end
            dragging = false
        end
    end)
end

makeDraggable(icon, function()
    main.Visible = true
end)

makeDraggable(top, function() end)

minimize.MouseButton1Click:Connect(function()
    main.Visible = false
end)

player.CharacterAdded:Connect(function()
    stopFlying()
    task.wait(0.5)
    updateCharacter()
end)

updateCharacter()

main.Visible = true
icon.Visible = true
