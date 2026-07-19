local raycastParams = RaycastParams.new()
raycastParams.FilterDescendantsInstances = {player.Character}
raycastParams.FilterType = Enum.RaycastFilterType.Blacklist

local raycastResult = workspace:Raycast(firePosition, direction * 100, raycastParams)

if raycastResult then
    local hitPart = raycastResult.Instance
    -- ตรวจสอบว่าโดนตัวละครศัตรูหรือไม่ แล้วลดเลือด
end
