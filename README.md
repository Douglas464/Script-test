
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

local flying = false
local speed = 50
local connection
local bodyVelocity
local bodyGyro

local gui = Instance.new("ScreenGui")
gui.Name = "FlyGUI"
gui.ResetOnSpawn = false
gui.Parent = game:GetService("CoreGui")

local button = Instance.new("TextButton")
button.Size = UDim2.new(0, 130, 0, 45)
button.Position = UDim2.new(0.5, -65, 0.8, 0)
button.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.TextSize = 18
button.Text = "VOAR: OFF"
button.Parent = gui

local function stopFlying()
    flying = false
    button.Text = "VOAR: OFF"

    if connection then
        connection:Disconnect()
        connection = nil
    end

    if bodyVelocity then
        bodyVelocity:Destroy()
        bodyVelocity = nil
    end

    if bodyGyro then
        bodyGyro:Destroy()
        bodyGyro = nil
    end
end

local function startFlying()
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoid = character:WaitForChild("Humanoid")
    local root = character:WaitForChild("HumanoidRootPart")

    flying = true
    button.Text = "VOAR: ON"

    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(100000, 100000, 100000)
    bodyVelocity.Velocity = Vector3.zero
    bodyVelocity.Parent = root

    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(100000, 100000, 100000)
    bodyGyro.P = 10000
    bodyGyro.CFrame = root.CFrame
    bodyGyro.Parent = root

    humanoid.PlatformStand = true

    connection = RunService.RenderStepped:Connect(function()
        if not flying then return end

        local camera = workspace.CurrentCamera
        local direction = humanoid.MoveDirection

        bodyVelocity.Velocity = direction * speed + Vector3.new(0, 5, 0)
        bodyGyro.CFrame = camera.CFrame
    end)
end

button.MouseButton1Click:Connect(function()
    if flying then
        stopFlying()
    else
        startFlying()
    end
end)

player.CharacterAdded:Connect(function()
    stopFlying()
end)
