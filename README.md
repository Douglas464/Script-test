
local floatingIcon = Instance.new("TextButton")
floatingIcon.Name = "FloatingIcon"
floatingIcon.Size = UDim2.new(0, 55, 0, 55)
floatingIcon.Position = UDim2.new(0, 20, 0.5, 0)
floatingIcon.BackgroundColor3 = Color3.fromRGB(45, 110, 190)
floatingIcon.Text = "M"
floatingIcon.TextColor3 = Color3.new(1, 1, 1)
floatingIcon.TextSize = 25
floatingIcon.Font = Enum.Font.GothamBold
floatingIcon.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(1, 0)
corner.Parent = floatingIcon

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(120, 190, 255)
stroke.Thickness = 2
stroke.Parent = floatingIcon

local dragging = false
local moved = false
local dragStart
local startPosition

floatingIcon.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or
       input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        moved = false
        dragStart = input.Position
        startPosition = floatingIcon.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or
       input.UserInputType == Enum.UserInputType.Touch) then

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
    end
end)

minimize.MouseButton1Click:Connect(function()
    main.Visible = false
end)
