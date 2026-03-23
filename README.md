-- Slap Power 30
local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

local slapPower = 30

local function slap(hit)
	if hit.Parent:FindFirstChild("Humanoid") then
		local target = hit.Parent
		local root = target:FindFirstChild("HumanoidRootPart")
		
		if root then
			local myRoot = character:FindFirstChild("HumanoidRootPart")
			
			if myRoot then
				local direction = (root.Position - myRoot.Position).Unit
				
				root.Velocity = direction * slapPower + Vector3.new(0, slapPower, 0)
			end
		end
	end
end

-- Slap on touch
character:WaitForChild("HumanoidRootPart").Touched:Connect(slap)
