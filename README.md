local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer

local lockEvent = ReplicatedStorage:WaitForChild("SetDuelTarget")
local espEvent = ReplicatedStorage:WaitForChild("SetEnemyZoneESP")
local grabEvent = ReplicatedStorage:WaitForChild("InstantGrab")
local jumpEvent = ReplicatedStorage:WaitForChild("ToggleInfiniteJump")

-- Infinite Jump
local infiniteJumpEnabled = false
jumpEvent.OnClientEvent:Connect(function(state)
	infiniteJumpEnabled = state
end)

UserInputService.JumpRequest:Connect(function()
	if infiniteJumpEnabled and player.Character then
		local hum = player.Character:FindFirstChild("Humanoid")
		if hum then
			hum:ChangeState(Enum.HumanoidStateType.Jumping)
		end
	end
end)

-- Lock On
local duelTarget = nil
local lockEnabled = false

lockEvent.OnClientEvent:Connect(function(target)
	duelTarget = target
	lockEnabled = false
end)

UserInputService.InputBegan:Connect(function(input, processed)
	if processed then return end
	
	if input.KeyCode == Enum.KeyCode.Q and duelTarget then
		lockEnabled = not lockEnabled
	end
	
	if input.KeyCode == Enum.KeyCode.E then
		if not workspace:FindFirstChild("Brainrots") then return end
		local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
		if not root then return end
		
		local MAX_DISTANCE = 12
		local closest, shortest = nil, MAX_DISTANCE
		
		for _, b in pairs(workspace.Brainrots:GetChildren()) do
			if b:IsA("BasePart") then
				local dist = (root.Position - b.Position).Magnitude
				if dist < shortest then
					shortest = dist
					closest = b
				end
			end
		end
		
		if closest then
			grabEvent:FireServer(closest)
		end
	end
end)

RunService.RenderStepped:Connect(function()
	if lockEnabled and duelTarget and duelTarget.Character and player.Character then
		local root = player.Character:FindFirstChild("HumanoidRootPart")
		local targetRoot = duelTarget.Character:FindFirstChild("HumanoidRootPart")
		if root and targetRoot then
			local lookAt = CFrame.new(root.Position, targetRoot.Position)
			root.CFrame = root.CFrame:Lerp(lookAt, 0.15)
		end
	end
end)

-- ESP
local currentHighlight
espEvent.OnClientEvent:Connect(function(zone)
	if currentHighlight then
		currentHighlight:Destroy()
		currentHighlight = nil
	end
	
	if zone then
		local highlight = Instance.new("Highlight")
		highlight.FillColor = Color3.fromRGB(255,0,0)
		highlight.FillTransparency = 0.4
		highlight.OutlineColor = Color3.fromRGB(255,255,255)
		highlight.Parent = zone
		currentHighlight = highlight
	end
end)
