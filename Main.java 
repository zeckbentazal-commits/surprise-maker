import io.javalin.Javalin;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;

public class Main {

    public static void main(String[] args) {
        int port = Integer.parseInt(System.getenv().getOrDefault("PORT", "7070"));
        Javalin app = Javalin.create().start(port);

        app.get("/", ctx -> {
            String name = ctx.queryParam("to");
            String type = ctx.queryParam("type");
            String message = ctx.queryParam("msg");

            if (name != null && type != null && message != null) {
                ctx.html(buildSurprisePage(name, type, message));
            } else {
                ctx.html(buildCreatorPage(null));
            }
        });

        app.post("/generate", ctx -> {
            String name = ctx.formParam("to");
            String type = ctx.formParam("type");
            String message = ctx.formParam("msg");

            if (name == null || name.isBlank() || message == null || message.isBlank()) {
                ctx.html(buildCreatorPage("Please fill out both the name and message!"));
                return;
            }

            String encodedName = URLEncoder.encode(name.trim(), StandardCharsets.UTF_8);
            String encodedMsg = URLEncoder.encode(message.trim(), StandardCharsets.UTF_8);

            String baseUrl = ctx.scheme() + "://" + ctx.host() + "/";
            String shareableLink = baseUrl + "?to=" + encodedName + "&type=" + type + "&msg=" + encodedMsg;

            ctx.html(buildCreatorPage(shareableLink));
        });
    }

    private static String buildCreatorPage(String generatedLink) {
        String resultHtml = "";
        if (generatedLink != null && generatedLink.startsWith("http")) {
            resultHtml = """
                <div class="share-box">
                    <p><strong>Your Surprise Link is Ready:</strong></p>
                    <input type="text" id="shareUrl" value="%s" readonly>
                    <button type="button" onclick="navigator.clipboard.writeText(document.getElementById('shareUrl').value); alert('Copied!')">Copy Link 📋</button>
                    <a href="%s"><button type="button" class="secondary-btn">Preview Surprise 👀</button></a>
                </div>
            """.formatted(generatedLink, generatedLink);
        } else if (generatedLink != null) {
            resultHtml = "<p style='color:red;'>" + generatedLink + "</p>";
        }

        return """
            <!DOCTYPE html>
            <html>
            <head>
                <meta name="viewport" content="width=device-width, initial-scale=1.0">
                <title>Java Surprise Maker</title>
                %s
            </head>
            <body>
                <div class="container">
                    <h1>✨ Surprise Link Maker</h1>
                    <form action="/generate" method="post">
                        <label>Recipient's Name</label>
                        <input type="text" name="to" placeholder="e.g., Alex" required>

                        <label>Choose Surprise & Occasion</label>
                        <select name="type">
                            <option value="box">🎁 Mystery Gift Box (Tap 3x)</option>
                            <option value="envelope">💌 Special Envelope</option>
                            <option value="scratch">🪙 Gold Scratch-Off Card</option>
                            <option value="cake">🎂 Birthday Cake (Blow Candle)</option>
                        </select>

                        <label>Your Secret Message</label>
                        <textarea name="msg" placeholder="Write your surprise message..." required></textarea>

                        <button type="submit">Generate Surprise Link 🔗</button>
                    </form>
                    %s
                </div>
            </body>
            </html>
        """.formatted(getBaseStyles("#f4f6fb", "#ffffff", "#6c5ce7", "#2d3436"), resultHtml);
    }

    private static String buildSurprisePage(String name, String type, String message) {
        String safeName = escapeHtml(name);
        String safeMsg = escapeHtml(message);

        String bg = "#f4f6fb", card = "#ffffff", accent = "#6c5ce7", text = "#2d3436";
        String header = "A Surprise For " + safeName + "!";
        String interactiveHtml = "";

        if (type.equals("box")) {
            bg = "#2c1e4a"; card = "#3d2b63"; accent = "#f1c40f"; text = "#ffffff";
            header = "A Mystery Gift for " + safeName + "!";
            interactiveHtml = """
                <p id="hint">Tap the mystery box <strong>3 times</strong> to unlock!</p>
                <div id="emoji" class="big-emoji" onclick="tapBox()">🎁</div>
                <script>
                    let taps = 0;
                    function tapBox() {
                        taps++;
                        let el = document.getElementById('emoji');
                        if (taps === 1) { document.getElementById('hint').innerHTML = 'Keep tapping! <b>2 more taps</b>...'; el.style.transform = 'scale(1.15)'; }
                        else if (taps === 2) { document.getElementById('hint').innerHTML = 'Almost open! <b>1 last tap</b>...'; el.style.transform = 'scale(1.3)'; }
                        else { el.textContent = '🎊'; document.getElementById('hint').textContent = 'Surprise Unlocked!'; reveal(); }
                    }
                </script>
            """;
        } else if (type.equals("envelope")) {
            bg = "#fdf0ed"; card = "#ffffff"; accent = "#d63031"; text = "#2d3436";
            header = "Special Delivery for " + safeName;
            interactiveHtml = """
                <p id="hint">Tap the sealed envelope to read your letter!</p>
                <div id="emoji" class="big-emoji" onclick="this.textContent='📩'; document.getElementById('hint').textContent='Letter Opened!'; reveal();">💌</div>
            """;
        } else if (type.equals("scratch")) {
            bg = "#1e272e"; card = "#2f3640"; accent = "#00d2d3"; text = "#ffffff";
            header = "Lucky Card for " + safeName + "!";
            interactiveHtml = """
                <p>Rub your finger over the silver card to reveal!</p>
                <div class="scratch-wrapper">
                    <span>%s</span>
                    <canvas id="canvas" width="280" height="160"></canvas>
                </div>
                <script>
                    let c = document.getElementById('canvas'), ctx = c.getContext('2d'), down = false;
                    ctx.fillStyle = '#b2bec3'; ctx.fillRect(0,0,280,160);
                    ctx.fillStyle = '#2d3436'; ctx.font = 'bold 18px sans-serif'; ctx.textAlign = 'center';
                    ctx.fillText('✨ SCRATCH HERE ✨', 140, 86);
                    function scratch(x, y) { ctx.globalCompositeOperation = 'destination-out'; ctx.beginPath(); ctx.arc(x, y, 22, 0, Math.PI*2); ctx.fill(); }
                    c.addEventListener('touchstart', () => down = true);
                    c.addEventListener('touchend', () => down = false);
                    c.addEventListener('touchmove', e => { if(!down) return; e.preventDefault(); let r = c.getBoundingClientRect(); scratch(e.touches[0].clientX - r.left, e.touches[0].clientY - r.top); });
                    c.addEventListener('mousedown', () => down = true);
                    c.addEventListener('mouseup', () => down = false);
                    c.addEventListener('mousemove', e => { if(!down) return; let r = c.getBoundingClientRect(); scratch(e.clientX - r.left, e.clientY - r.top); });
                </script>
            """.formatted(safeMsg);
        } else if (type.equals("cake")) {
            bg = "#fff0f6"; card = "#ffffff"; accent = "#ff6b81"; text = "#2d3436";
            header = "Happy Birthday, " + safeName + "! 🎉";
            interactiveHtml = """
                <p id="hint">Make a wish and tap the cake to blow out the candle!</p>
                <div id="emoji" class="big-emoji" onclick="this.textContent='🍰'; document.getElementById('hint').textContent='Wish made! Happy Birthday!'; reveal();">🎂</div>
            """;
        }

        String hiddenBoxClass = type.equals("scratch") ? "hidden" : "message-reveal hidden";

        return """
            <!DOCTYPE html>
            <html>
            <head>
                <meta name="viewport" content="width=device-width, initial-scale=1.0">
                <title>%s</title>
                <script src="https://jsdelivr.net"></script>
                %s
            </head>
            <body>
                <div class="container">
                    <h2>%s</h2>
                    %s
                    <div id="msg-card" class="%s">
                        <p style="font-size: 1.15rem; line-height: 1.5; margin: 0;">%s</p>
                    </div>
                    <a href="/"><button class="secondary-btn" style="margin-top: 25px;">Make Your Own Surprise ✨</button></a>
                </div>
                <script>
                    function reveal() {
                        document.getElementById('msg-card').classList.remove('hidden');
                        confetti({ particleCount: 100, spread: 70, origin: { y: 0.6 } });
                    }
                </script>
            </body>
            </html>
        """.formatted(header, getBaseStyles(bg, card, accent, text), header, interactiveHtml, hiddenBoxClass, safeMsg);
    }

    private static String getBaseStyles(String bg, String card, String accent, String text) {
        return """
            <style>
                * { box-sizing: border-box; font-family: system-ui, sans-serif; }
                body { margin: 0; min-height: 100vh; background: %s; color: %s; display: flex; align-items: center; justify-content: center; padding: 20px; }
