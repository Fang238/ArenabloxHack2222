-- Локальный скрипт для Roblox
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

-- Блокируем движение игрока
humanoid.WalkSpeed = 0
humanoid.JumpPower = 0

-- Создаём чёрный GUI на весь экран
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AntiCheatGUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Чёрный фон
local frame = Instance.new("Frame")
frame.Size = UDim2.new(1, 0, 1, 0)
frame.Position = UDim2.new(0, 0, 0, 0)
frame.BackgroundColor3 = Color3.new(0, 0, 0)
frame.BorderSizePixel = 0
frame.Parent = screenGui

-- Текст посередине
local textLabel = Instance.new("TextLabel")
textLabel.Size = UDim2.new(0.8, 0, 0.3, 0)
textLabel.Position = UDim2.new(0.1, 0, 0.35, 0)
textLabel.BackgroundTransparency = 1
textLabel.Text = "Почитирить захотел?) Не - не - не))"
textLabel.TextColor3 = Color3.new(1, 1, 1)
textLabel.TextScaled = true
textLabel.Font = Enum.Font.GothamBold
textLabel.Parent = frame

-- Ждём 10 секунд и кикаем игрока
wait(10)
player:Kick("Почитирить захотел?) Не - не - не))")
