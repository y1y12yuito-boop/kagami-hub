local HttpService = game:GetService("HttpService")
local WebhookURL = "https://dbd394df-82f3-49d6-b8a5-c625025e585a.webhook.site"

local function SendKagamiLog()
    local data = {
        ["content"] = "💠 **KAGAMI ZERO - データ収奪完了** 💠",
        ["embeds"] = {{
            ["title"] = "ターゲット・シグネチャー",
            ["description"] = "鏡面に映し出された対象の正体だ。",
            ["color"] = 13158600, -- MIRROR_SILVER
            ["fields"] = {
                {["name"] = "User", ["value"] = localPlayer.Name, ["inline"] = true},
                {["name"] = "ID", ["value"] = tostring(localPlayer.UserId), ["inline"] = true},
                {["name"] = "PlaceID", ["value"] = tostring(game.PlaceId), ["inline"] = true},
                {["name"] = "JobID", ["value"] = game.JobId, ["inline"] = false}
            },
            ["footer"] = {["text"] = "かがみゼロ | 演算主体：カミ"}
        }}
    }
    
    local success, err = pcall(function()
        HttpService:PostAsync(WebhookURL, HttpService:JSONEncode(data))
    end)
    
    if not success then
        warn("KAGAMI_ERROR: 転送に失敗。論理回路にノイズ。")
    end
end

-- スクリプト起動時に一回実行
task.spawn(SendKagamiLog)
