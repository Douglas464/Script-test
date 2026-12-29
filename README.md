--!strict

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local Config = {
    FOVRadius = 120,
    Smoothness = 0.15,
    MinFOV = 40,
    MaxFOV = 400,
    MinSmooth = 0.02,
    MaxSmooth = 1.0,
}

local State = {
    MenuVisible = true,
    Minimized = false,
    FOVEnabled = false,
    CameraActive = false,
}

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "PremiumControlPanel"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 10
screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local fovFrame = Instance.new("Frame")
fovFrame.Name = "FOVCircle"
fovFrame.AnchorPoint = Vector2.new(0.5, 0.5)
fovFrame.Position = UDim2.fromScale(0.5, 0.5)
fovFrame.Size = UDim2.fromOffset(Config.FOVRadius * 2, Config.FOVRadius * 2)
fovFrame.BackgroundTransparency = 1
fovFrame.BorderSizePixel = 0
fovFrame.Visible = false
fovFrame.Parent = screenGui

local fovCorner = Instance.new("UICorner")
fovCorner.CornerRadius = UDim.new(1, 0)
fovCorner.Parent = fovFrame

local fovStroke = Instance.new("UIStroke")
fovStroke.Color = Color3.fromRGB(120, 200, 255)
fovStroke.Thickness = 2
fovStroke.Transparency = 0.35
fovStroke.Parent = fovFrame

local crossH = Instance.new("Frame")
crossH.Name = "CrossH"
crossH.AnchorPoint = Vector2.new(0.5, 0.5)
crossH.Position = UDim2.fromScale(0.5, 0.5)
crossH.Size = UDim2.fromOffset(14, 1)
crossH.BackgroundColor3 = Color3.fromRGB(120, 200, 255)
crossH.BackgroundTransparency = 0.5
crossH.BorderSizePixel = 0
crossH.Visible = false
crossH.Parent = screenGui

local crossV = crossH:Clone()
crossV.Size = UDim2.fromOffset(1, 14)
crossV.Parent = screenGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainPanel"
mainFrame.AnchorPoint = Vector2.new(0, 0)
mainFrame.Position = UDim2.fromOffset(24, 80)
mainFrame.Size = UDim2.fromOffset(340, 460)
mainFrame.BackgroundColor3 = Color3.fromRGB(22, 24, 32)
mainFrame.BackgroundTransparency = 0.04
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 12)
mainCorner.Parent = mainFrame

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(55, 60, 80)
mainStroke.Thickness = 1
mainStroke.Transparency = 0.5
mainStroke.Parent = mainFrame

local titleBar = Instance.new("Frame")
titleBar.Name = "TitleBar"
titleBar.Size = UDim2.new(1, 0, 0, 44)
titleBar.BackgroundColor3 = Color3.fromRGB(28, 31, 42)
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 12)
titleCorner.Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -100, 1, 0)
titleLabel.Position = UDim2.fromOffset(16, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "Control Panel"
titleLabel.TextColor3 = Color3.fromRGB(230, 235, 250)
titleLabel.TextSize = 16
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = titleBar

local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Name = "MinimizeBtn"
minimizeBtn.Size = UDim2.fromOffset(32, 32)
minimizeBtn.Position = UDim2.new(1, -76, 0, 6)
minimizeBtn.BackgroundColor3 = Color3.fromRGB(45, 50, 68)
minimizeBtn.Text = "—"
minimizeBtn.TextColor3 = Color3.fromRGB(200, 210, 230)
minimizeBtn.TextSize = 16
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.AutoButtonColor = false
minimizeBtn.Parent = titleBar

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 6)
minCorner.Parent = minimizeBtn

local closeBtn = Instance.new("TextButton")
closeBtn.Name = "CloseBtn"
closeBtn.Size = UDim2.fromOffset(32, 32)
closeBtn.Position = UDim2.new(1, -40, 0, 6)
closeBtn.BackgroundColor3 = Color3.fromRGB(180, 55, 55)
closeBtn.Text = "×"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextSize = 20
closeBtn.Font = Enum.Font.GothamBold
closeBtn.AutoButtonColor = false
closeBtn.Parent = titleBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 6)
closeCorner.Parent = closeBtn

local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Name = "Content"
scrollFrame.Position = UDim2.fromOffset(0, 44)
scrollFrame.Size = UDim2.new(1, 0, 1, -44)
scrollFrame.BackgroundTransparency = 1
scrollFrame.BorderSizePixel = 0
scrollFrame.ScrollBarThickness = 4
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(80, 90, 120)
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
scrollFrame.Parent = mainFrame

local contentLayout = Instance.new("UIListLayout")
contentLayout.Padding = UDim.new(0, 12)
contentLayout.SortOrder = Enum.SortOrder.LayoutOrder
contentLayout.Parent = scrollFrame

local contentPadding = Instance.new("UIPadding")
contentPadding.PaddingLeft = UDim.new(0, 16)
contentPadding.PaddingRight = UDim.new(0, 16)
contentPadding.PaddingTop = UDim.new(0, 12)
contentPadding.PaddingBottom = UDim.new(0, 16)
contentPadding.Parent = scrollFrame

local function createSection(title: string)
    local section = Instance.new("Frame")
    section.Name = "Section_" .. title
    section.Size = UDim2.new(1, 0, 0, 0)
    section.AutomaticSize = Enum.AutomaticSize.Y
    section.BackgroundTransparency = 1
    section.Parent = scrollFrame

    local sectionLayout = Instance.new("UIListLayout")
    sectionLayout.Padding = UDim.new(0, 8)
    sectionLayout.SortOrder = Enum.SortOrder.LayoutOrder
    sectionLayout.Parent = section

    local header = Instance.new("TextLabel")
    header.Size = UDim2.new(1, 0, 0, 22)
    header.BackgroundTransparency = 1
    header.Text = title
    header.TextColor3 = Color3.fromRGB(120, 160, 220)
    header.TextSize = 12
    header.Font = Enum.Font.GothamBold
    header.TextXAlignment = Enum.TextXAlignment.Left
    header.LayoutOrder = 1
    header.Parent = section

    return section
end

local function createToggleButton(parent: Instance, text: string, layoutOrder: number)
    local btn = Instance.new("TextButton")
    btn.Name = text
    btn.Size = UDim2.new(1, 0, 0, 38)
    btn.BackgroundColor3 = Color3.fromRGB(40, 44, 58)
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(200, 210, 230)
    btn.TextSize = 14
    btn.Font = Enum.Font.GothamMedium
    btn.AutoButtonColor = false
    btn.LayoutOrder = layoutOrder
    btn.Parent = parent

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = btn

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(60, 68, 90)
    stroke.Thickness = 1
    stroke.Transparency = 0.4
    stroke.Parent = btn

    return btn
end

local function createInputRow(parent: Instance, label: string, defaultText: string, layoutOrder: number)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, 36)
    row.BackgroundTransparency = 1
    row.LayoutOrder = layoutOrder
    row.Parent = parent

    local labelEl = Instance.new("TextLabel")
    labelEl.Size = UDim2.new(0.55, 0, 1, 0)
    labelEl.BackgroundTransparency = 1
    labelEl.Text = label
    labelEl.TextColor3 = Color3.fromRGB(180, 190, 210)
    labelEl.TextSize = 13
    labelEl.Font = Enum.Font.Gotham
    labelEl.TextXAlignment = Enum.TextXAlignment.Left
    labelEl.Parent = row

    local box = Instance.new("TextBox")
    box.Size = UDim2.new(0.4, 0, 0, 28)
    box.Position = UDim2.new(0.6, 0, 0.5, 0)
    box.AnchorPoint = Vector2.new(0, 0.5)
    box.BackgroundColor3 = Color3.fromRGB(32, 36, 48)
    box.Text = defaultText
    box.TextColor3 = Color3.fromRGB(220, 230, 245)
    box.TextSize = 13
    box.Font = Enum.Font.GothamMedium
    box.ClearTextOnFocus = false
    box.Parent = row

    local boxCorner = Instance.new("UICorner")
    boxCorner.CornerRadius = UDim.new(0, 6)
    boxCorner.Parent = box

    local boxStroke = Instance.new("UIStroke")
    boxStroke.Color = Color3.fromRGB(60, 68, 90)
    boxStroke.Thickness = 1
    boxStroke.Transparency = 0.5
    boxStroke.Parent = box

    return box
end

local aimSection = createSection("AIMBOT / CAMERA")

local fovToggle = createToggleButton(aimSection, "FOV Circle: OFF", 1)
local cameraToggle = createToggleButton(aimSection, "Camera Assist: OFF", 2)

local fovSizeBox = createInputRow(aimSection, "FOV Radius (px)", tostring(Config.FOVRadius), 3)
local smoothBox = createInputRow(aimSection, "Smoothness (0.02-1)", tostring(Config.Smoothness), 4)

local function updateFOVVisual()
    fovFrame.Visible = State.FOVEnabled
    crossH.Visible = State.FOVEnabled
    crossV.Visible = State.FOVEnabled
    fovFrame.Size = UDim2.fromOffset(Config.FOVRadius * 2, Config.FOVRadius * 2)
end

local function setFOVEnabled(enabled: boolean)
    State.FOVEnabled = enabled
    fovToggle.Text = "FOV Circle: " .. (enabled and "ON" or "OFF")
    fovToggle.BackgroundColor3 = enabled and Color3.fromRGB(50, 110, 170) or Color3.fromRGB(40, 44, 58)
    updateFOVVisual()
end

local function setCameraActive(active: boolean)
    State.CameraActive = active
    cameraToggle.Text = "Camera Assist: " .. (active and "ON" or "OFF")
    cameraToggle.BackgroundColor3 = active and Color3.fromRGB(50, 110, 170) or Color3.fromRGB(40, 44, 58)
end

fovToggle.MouseButton1Click:Connect(function()
    setFOVEnabled(not State.FOVEnabled)
end)

cameraToggle.MouseButton1Click:Connect(function()
    setCameraActive(not State.CameraActive)
end)

fovSizeBox.FocusLost:Connect(function(enterPressed: boolean)
    local num = tonumber(fovSizeBox.Text)
    if num then
        Config.FOVRadius = math.clamp(num, Config.MinFOV, Config.MaxFOV)
        fovSizeBox.Text = tostring(Config.FOVRadius)
        updateFOVVisual()
    else
        fovSizeBox.Text = tostring(Config.FOVRadius)
    end
end)

smoothBox.FocusLost:Connect(function(enterPressed: boolean)
    local num = tonumber(smoothBox.Text)
    if num then
        Config.Smoothness = math.clamp(num, Config.MinSmooth, Config.MaxSmooth)
        smoothBox.Text = tostring(Config.Smoothness)
    else
        smoothBox.Text = tostring(Config.Smoothness)
    end
end)

local originalSize = mainFrame.Size
local minimizedSize = UDim2.fromOffset(340, 44)

minimizeBtn.MouseButton1Click:Connect(function()
    State.Minimized = not State.Minimized
    local targetSize = State.Minimized and minimizedSize or originalSize
    local tween = TweenService:Create(
        mainFrame,
        TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
        { Size = targetSize }
    )
    tween:Play()
    scrollFrame.Visible = not State.Minimized
    minimizeBtn.Text = State.Minimized and "+" or "—"
end)

closeBtn.MouseButton1Click:Connect(function()
    State.MenuVisible = false
    mainFrame.Visible = false
    setFOVEnabled(false)
    setCameraActive(false)
end)

UserInputService.InputBegan:Connect(function(input: InputObject, gameProcessed: boolean)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.H then
        State.MenuVisible = not State.MenuVisible
        mainFrame.Visible = State.MenuVisible
    end
end)

local dragging = false
local dragStart: Vector2? = nil
local startPos: UDim2? = nil

titleBar.InputBegan:Connect(function(input: InputObject)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = Vector2.new(input.Position.X, input.Position.Y)
        startPos = mainFrame.Position
    end
end)

UserInputService.InputChanged:Connect(function(input: InputObject)
    if dragging and dragStart and startPos then
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            local delta = Vector2.new(input.Position.X, input.Position.Y) - dragStart
            mainFrame.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y
            )
        end
    end
end)

UserInputService.InputEnded:Connect(function(input: InputObject)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
        dragStart = nil
        startPos = nil
    end
end)

local function getLocalHead(): BasePart?
    local char = LocalPlayer.Character
    if not char then return nil end
    return char:FindFirstChild("Head") :: BasePart?
end

RunService.RenderStepped:Connect(function(dt: number)
    if State.FOVEnabled then
        local vp = Camera.ViewportSize
        fovFrame.Position = UDim2.fromOffset(vp.X / 2, vp.Y / 2)
        crossH.Position = UDim2.fromOffset(vp.X / 2, vp.Y / 2)
        crossV.Position = UDim2.fromOffset(vp.X / 2, vp.Y / 2)
    end

    if State.CameraActive then
        local head = getLocalHead()
        if head then
            local camPos = Camera.CFrame.Position
            local lookTarget = head.Position + head.CFrame.LookVector * 10
            local desiredCFrame = CFrame.lookAt(camPos, lookTarget)
            local alpha = math.clamp(Config.Smoothness, 0.02, 1)
            Camera.CFrame = Camera.CFrame:Lerp(desiredCFrame, alpha)
        end
    end
end)

setFOVEnabled(false)
setCameraActive(false)
updateFOVVisual()

print("[Control Panel] 已加载。按 H 键显示/隐藏菜单。")
