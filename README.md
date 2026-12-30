"""
Instagram Reels Edition (9:16 — 1080x1920, 30 fps, 21 Seconds Seamless Loop)
Midnight Blue Pure ASCII-Shader Vinyl Turntable
- Dense, seamless 6x8 ASCII texture across the entire scene, from the table to the bookshelf, wall, curtains, planter, deck, and mug
- Color palette: Midnight Navy / Royal Sapphire / Steel Blue / Arctic Cyan + Magenta accents
- No English words in the artwork — only small numbers and ASCII symbols

Installation:
  pip install pillow
  pip install "imageio[ffmpeg]"     # To create an Instagram-ready 1080x1920 MP4 directly

Run:
  python vintage_vinyl_ascii_reels.py

Keyboard shortcuts:
  V       = Full HD 1080x1920, Export 21s MP4 (ready to upload directly to Instagram Reels)
  S       = Full HD 1080x1920 Save PNG cover image
  G       = Save a quick 540x960 GIF
  C       = Replay from the beginning
  Space   = Pause / Play
  R       = Reverse rotation direction
  + / -   = Increase / decrease speed
  Q / Esc = Quit
"""
import math
import os
import random
import time
import tkinter as tk
from PIL import Image, ImageChops, ImageDraw, ImageFilter, ImageFont, ImageTk

# ---------------- Settings (Exact 9:16 & 21-Second Reels) ----------------
SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))

W, H = 540, 960
EXPORT_W, EXPORT_H = 1080, 1920
EXPORT_SECONDS = 21.0
STATUS_H = 28
FPS = 30
FRAME_MS = 1000.0 / FPS
SPIN_DEG_PER_SEC = 42.0

# Transition timing
T_FADE_END = 0.90
T_ARM_START = 0.55
T_LIFT_END = 0.95
T_SWING_END = 2.05
T_DROP_END = 2.45
VU_PEAK_TARGET = 0.88
VU_SWEEP_DUR = 1.20
TRACK_LENGTH_SEC = 19.0

# Vinyl record
CX_REC, CY_REC = 246, 596
RX, RY = 225, 126
RIM_DEPTH = 20
DISC_TEX_SIZE = 512
DISC_R = 252
LABEL_R = 66
CAM_DIST = 1050.0

# Tonearm
PIVOT_X, PIVOT_Y = 456, 452
STYLUS_LOCAL = (-54.0, 150.0)
PARK_SWING_DEG = 38.0
ARM_PATCH_SIZE = 400

# Lamp and coffee mug
LAMP_CX, LAMP_CY, LAMP_R = 456, 364, 45
MUG_X0, MUG_Y0 = 56, 768
MUG_W, MUG_H = 54, 52

# Analog meter and timer deck
DECK_BOX = (142, 312, 374, 452)
VU_BOX = (153, 320, 301, 388)
DIAL_BOX = (310, 326, 366, 382)
TIMER_BOXES = [
    (153, 396, 219, 438, "ELAPSED"),
    (226, 396, 292, 438, "REMAIN"),
    (299, 396, 365, 438, "LAP"),
]
PROG_BAR = (153, 443, 365, 446)

# Dense ASCII numbers and symbols based on brightness (no vowels, so no English words can form!)
ASCII_TIERS = (
    ".:;-~'`",
    ":;|!1/=+-<>",
    "234567{}[]()^*?$cnszv",
    "089#$%&@BHMNRW",
)
GROOVE_ASCII = "~-=:./|*+<>[]{}0123456789#;"
LABEL_ASCII = "~-=:.*+0123456789#|"

random.seed(42)

RESAMPLE_LANCZOS = getattr(Image, "Resampling", Image).LANCZOS
RESAMPLE_BICUBIC = getattr(Image, "Resampling", Image).BICUBIC
RESAMPLE_BILINEAR = getattr(Image, "Resampling", Image).BILINEAR


# ---------------- Helper functions ----------------
def clamp(v, a=0.0, b=1.0):
    return a if v < a else (b if v > b else v)


def smooth(a, b, x):
    t = clamp((x - a) / (b - a))
    return t * t * (3.0 - 2.0 * t)


def ease_in_out_cubic(t):
    t = clamp(t)
    return 4.0 * t * t * t if t < 0.5 else 1.0 - ((-2.0 * t + 2.0) ** 3) / 2.0


def ease_out_cubic(t):
    t = clamp(t)
    return 1.0 - (1.0 - t) ** 3


def project_3d(x, y, z):
    d = max(240.0, CAM_DIST - z)
    scale = CAM_DIST / d
    return CX_REC + x * scale, CY_REC + (z * 0.56 - y * 0.94) * scale, scale


def catmull_rom_open(pts, samples=12):
    if len(pts) < 2:
        return pts
    ext = [pts[0]] + list(pts) + [pts[-1]]
    out = []
    for i in range(1, len(ext) - 2):
        p0, p1, p2, p3 = ext[i - 1], ext[i], ext[i + 1], ext[i + 2]
        for s in range(samples):
            t = s / samples
            t2, t3 = t * t, t * t * t
            x = 0.5 * (
                (2.0 * p1[0]) + (-p0[0] + p2[0]) * t
                + (2.0 * p0[0] - 5.0 * p1[0] + 4.0 * p2[0] - p3[0]) * t2
                + (-p0[0] + 3.0 * p1[0] - 3.0 * p2[0] + p3[0]) * t3
            )
            y = 0.5 * (
                (2.0 * p1[1]) + (-p0[1] + p2[1]) * t
                + (2.0 * p0[1] - 5.0 * p1[1] + 4.0 * p2[1] - p3[1]) * t2
                + (-p0[1] + 3.0 * p1[1] - 3.0 * p2[1] + p3[1]) * t3
            )
            out.append((x, y))
    out.append(pts[-1])
    return out


def load_mono_font(px_size, bold=False):
    candidates = (
        [
            r"C:\Windows\Fonts\consolab.ttf",
            r"C:\Windows\Fonts\courbd.ttf",
            "/usr/share/fonts/truetype/dejavu/DejaVuSansMono-Bold.ttf",
            "/usr/share/fonts/truetype/liberation/LiberationMono-Bold.ttf",
            "/System/Library/Fonts/Menlo.ttc",
        ]
        if bold
        else [
            r"C:\Windows\Fonts\consola.ttf",
            r"C:\Windows\Fonts\lucon.ttf",
            r"C:\Windows\Fonts\cour.ttf",
            "/usr/share/fonts/truetype/dejavu/DejaVuSansMono.ttf",
            "/usr/share/fonts/truetype/liberation/LiberationMono-Regular.ttf",
            "/System/Library/Fonts/Menlo.ttc",
        ]
    )
    candidates.extend([
        r"C:\Windows\Fonts\arialbd.ttf",
        "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf",
    ])
    for path in candidates:
        if os.path.exists(path):
            try:
                return ImageFont.truetype(path, px_size)
            except OSError:
                pass
    try:
        return ImageFont.load_default(size=px_size)
    except TypeError:
        return ImageFont.load_default()


def draw_centered_text(draw, cx, cy, text, font, fill):
    try:
        draw.text((cx, cy), text, font=font, fill=fill, anchor="mm")
    except ValueError:
        bb = draw.textbbox((0, 0), text, font=font)
        draw.text((cx - (bb[2] - bb[0]) / 2 - bb[0], cy - (bb[3] - bb[1]) / 2 - bb[1]), text, font=font, fill=fill)


def add_radial_glow(canvas, cx, cy, radius, color, strength=1.0, power=2.1):
    r_int = int(math.ceil(radius))
    x0, y0 = max(0, int(cx - r_int)), max(0, int(cy - r_int))
    x1, y1 = min(canvas.width, int(cx + r_int)), min(canvas.height, int(cy + r_int))
    if x0 >= x1 or y0 >= y1:
        return
    crop = canvas.crop((x0, y0, x1, y1))
    cp = crop.load()
    cr, cg, cb = color
    inv_r = 1.0 / radius
    for y in range(y1 - y0):
        dy = (y0 + y - cy) * inv_r
        for x in range(x1 - x0):
            d = math.hypot((x0 + x - cx) * inv_r, dy)
            if d < 1.0:
                w = ((1.0 - d) ** power) * strength
                pr, pg, pb = cp[x, y]
                cp[x, y] = (
                    min(255, int(pr + cr * w)),
                    min(255, int(pg + cg * w)),
                    min(255, int(pb + cb * w)),
                )
    canvas.paste(crop, (x0, y0))


def paste_rgba_clipped(dst, src, x0, y0):
    dw, dh = dst.size
    sw, sh = src.size
    ix0, iy0 = int(round(x0)), int(round(y0))
    cx0, cy0 = max(0, ix0), max(0, iy0)
    cx1, cy1 = min(dw, ix0 + sw), min(dh, iy0 + sh)
    if cx0 >= cx1 or cy0 >= cy1:
        return
    crop = src.crop((cx0 - ix0, cy0 - iy0, cx1 - ix0, cy1 - iy0))
    dst.paste(crop, (cx0, cy0), crop)


def fmt_mmss(sec):
    s = max(0, int(sec))
    return f"{s // 60:02d}:{s % 60:02d}"


def fmt_lap(sec):
    m = int(sec) // 60
    return f"{m:02d}:{sec - m * 60:04.1f}"


def get_parked_stylus_world():
    th = math.radians(PARK_SWING_DEG)
    dx, dy = STYLUS_LOCAL
    return PIVOT_X + dx * math.cos(th) + dy * math.sin(th), PIVOT_Y - dx * math.sin(th) + dy * math.cos(th)


def get_play_stylus_world():
    return PIVOT_X + STYLUS_LOCAL[0], PIVOT_Y + STYLUS_LOCAL[1]


# ---------------- Dense blue ASCII shader for the entire scene ----------------
def apply_dense_ascii_shader(scene_rgb, f_grid, skip_boxes=()):
    """
    Converts the entire scene (wall, curtains, bookshelf,
    table, planter, deck, lamp base, and coffee mug) into a seamless dense 6x8 ASCII grid, matching the original screenshot layout.
    """
    cw, ch_h = 6, 8
    glyphs = {}
    for ch in set("".join(ASCII_TIERS)):
        m = Image.new("L", (cw, ch_h), 0)
        draw_centered_text(ImageDraw.Draw(m), cw / 2.0, ch_h / 2.0 - 0.3, ch, f_grid, 255)
        glyphs[ch] = m

    # Keep the original scene as a dark base and overlay bright small numbers/symbols
    out = scene_rgb.point(lambda v: int(v * 0.40))
    sp = scene_rgb.load()

    for gy in range(0, H, ch_h):
        ym = min(H - 1, gy + ch_h // 2)
        in_table = (gy >= 446)
        bot_fade = 1.0 - 0.30 * smooth(830, H, gy)
        for gx in range(0, W, cw):
            xm = min(W - 1, gx + cw // 2)
            skip = False
            for bx0, by0, bx1, by1 in skip_boxes:
                if bx0 <= xm <= bx1 and by0 <= ym <= by1:
                    skip = True
                    break
            if skip:
                continue

            r, g, b = sp[xm, ym]
            lum = 0.299 * r + 0.587 * g + 0.114 * b

            if lum < 44:
                tier = 0
            elif lum < 92:
                tier = 1
            elif lum < 148:
                tier = 2
            else:
                tier = 3

            ch = random.choice(ASCII_TIERS[tier])
            boost = (1.76 if tier >= 2 else 1.62) * random.uniform(0.84, 1.18) * bot_fade
            spark = 1.45 if (tier >= 2 and random.random() < 0.055) else 1.0

            # Keep the dense dark-blue ASCII texture visible even in shadowed areas
            min_r = 10 if in_table else 8
            min_g = 22 if in_table else 18
            min_b = 46 if in_table else 38
            cr = min(255, max(int(min_r * bot_fade), int(r * boost * spark + (32 if spark > 1 else 0))))
            cg = min(255, max(int(min_g * bot_fade), int(g * boost * spark + (44 if spark > 1 else 0))))
            cb = min(255, max(int(min_b * bot_fade), int(b * boost * spark + (62 if spark > 1 else 0))))
            out.paste((cr, cg, cb), (gx, gy), glyphs[ch])

    return out


# ---------------- Ambient life ----------------
def build_lamp_breath_sprite():
    sz = 280
    rgb = Image.new("RGB", (sz, sz), (112, 218, 255))
    alpha = Image.new("L", (sz, sz), 0)
    ap = alpha.load()
    half = sz / 2.0
    for y in range(sz):
        dy = (y - half) / half
        for x in range(sz):
            d = math.hypot((x - half) / half, dy)
            if d < 1.0:
                ap[x, y] = int(((1.0 - d) ** 2.35) * 80)
    return rgb, alpha


def build_dust_motes():
    rng = random.Random(99)
    return [
        {
            "bx": rng.uniform(345, 526),
            "by": rng.uniform(185, 545),
            "rad": rng.uniform(1.4, 3.0),
            "amp_x": rng.uniform(5.0, 14.0),
            "rise_spd": rng.uniform(6.0, 13.0),
            "phase": rng.uniform(0.0, math.tau),
            "is_rose": (i % 5 == 0),
        }
        for i in range(14)
    ]


def draw_dust_and_breathing_lamp(frame, lamp_rgb, lamp_alpha, motes, total_t):
    breath = 0.5 + 0.5 * math.sin(total_t * 1.15)
    glow = lamp_rgb.copy()
    glow.putalpha(lamp_alpha.point(lambda v: int(v * (0.28 + 0.62 * breath))))
    paste_rgba_clipped(frame, glow, LAMP_CX - 140, LAMP_CY - 140)

    od = ImageDraw.Draw(frame, "RGBA")
    span = 360.0
    for m in motes:
        y = 185.0 + ((m["by"] - 185.0 - total_t * m["rise_spd"]) % span)
        x = m["bx"] + math.sin(total_t * 0.75 + m["phase"]) * m["amp_x"]
        edge_fade = smooth(185.0, 235.0, y) * (1.0 - smooth(495.0, 545.0, y))
        alpha = int(edge_fade * (0.52 + 0.48 * math.sin(total_t * 1.8 + m["phase"] * 2.1)) * 110)
        if alpha <= 4:
            continue
        r = m["rad"]
        col = (255, 174, 214) if m["is_rose"] else (186, 238, 255)
        od.ellipse([x - r * 1.9, y - r * 1.9, x + r * 1.9, y + r * 1.9], fill=col + (alpha // 3,))
        od.ellipse([x - r * 0.75, y - r * 0.75, x + r * 0.75, y + r * 0.75], fill=col + (alpha,))


def draw_coffee_steam(frame, total_t):
    pw, ph = 108, 126
    ox, oy = MUG_X0 - 27, MUG_Y0 - 114
    patch = Image.new("RGBA", (pw, ph), (0, 0, 0, 0))
    pd = ImageDraw.Draw(patch)
    for x_off, spd, freq, amp, ph_off, tint in (
        (-8.0, 1.35, 3.6, 7.5, 0.0, (192, 236, 255)),
        (1.0, 1.15, 3.0, 9.2, 2.1, (226, 244, 255)),
        (9.0, 1.50, 4.1, 6.5, 4.3, (238, 206, 232)),
    ):
        steps = 22
        pts = [
            (
                pw / 2.0 + x_off + math.sin((s / steps) * freq - total_t * spd + ph_off) * (amp * (0.25 + 0.95 * (s / steps))) + (s / steps) * 4.5,
                ph - 10.0 - (s / steps) * 100.0,
            )
            for s in range(steps + 1)
        ]
        for s in range(steps):
            u = s / steps
            a = int((math.sin(u * math.pi) ** 0.9 * (1.0 - 0.35 * u)) * 82)
            if a > 3:
                pd.line([pts[s], pts[s + 1]], fill=tint + (a,), width=2 if u < 0.45 else 3)
    paste_rgba_clipped(frame, patch.filter(ImageFilter.GaussianBlur(radius=1.7)), ox, oy)


def draw_sound_wave_3d(frame, play_t, wave_k):
    if wave_k <= 0.01:
        return
    od = ImageDraw.Draw(frame, "RGBA")
    for r_base, y_base, segs, amp, spd, col, has_bars in (
        (200.0, 13.0, 76, 3.4, 1.4, (176, 138, 255), False),
        (155.0, 29.0, 88, 6.8, 2.2, (98, 232, 255), True),
        (100.0, 50.0, 68, 5.2, -1.9, (255, 88, 154), False),
    ):
        pts3 = []
        for i in range(segs):
            th = math.tau * i / segs
            w1, w2, w3 = math.sin(th * 5.0 - play_t * spd), math.cos(th * 3.0 + play_t * spd * 0.72), math.sin(th * 8.0 - play_t * spd * 1.35)
            rr = r_base + 2.2 * w2 * wave_k
            y = y_base * (0.65 + 0.35 * wave_k) + (0.48 * w1 + 0.34 * w2 + 0.18 * w3) * amp * wave_k
            sx, sy, sc = project_3d(rr * math.cos(th), y, rr * math.sin(th))
            pts3.append((sx, sy, rr * math.sin(th), sc, abs(0.55 * w1 + 0.45 * w3)))

        cr, cg, cb = col
        for i in range(segs):
            p0, p1 = pts3[i], pts3[(i + 1) % segs]
            front = clamp((0.5 * (p0[2] + p1[2]) + r_base) / (2.0 * r_base))
            od.line([(p0[0], p0[1]), (p1[0], p1[1])], fill=(cr, cg, cb, int((28 + 56 * front) * wave_k)), width=4 if front > 0.5 else 3)
            od.line([(p0[0], p0[1]), (p1[0], p1[1])], fill=(min(255, cr + 48), min(255, cg + 48), min(255, cb + 48), int((76 + 132 * front) * wave_k)), width=2 if front > 0.55 else 1)

        if has_bars:
            for i in range(0, segs, 2):
                sx, sy, z, sc, mag = pts3[i]
                front = clamp((z + r_base) / (2.0 * r_base))
                bar_h = (3.0 + 12.5 * mag) * wave_k * sc
                od.line(
                    [(sx, sy), (sx, sy - bar_h)],
                    fill=(int(cr + (255 - cr) * (mag * 0.55)), int(cg + (92 - cg) * (mag * 0.55)),
                          int(cb + (158 - cb) * (mag * 0.55)), int((52 + 120 * front) * wave_k)),
                    width=1,
                )


def build_stylus_ripples(ew, eh, px0, py0, play_t, is_active):
    if not is_active or play_t <= 0.0:
        return None
    ref = Image.new("RGB", (ew // 2, eh // 2), (0, 0, 0))
    rd = ImageDraw.Draw(ref, "RGBA")
    sx, sy = get_play_stylus_world()
    lx, ly = (sx - px0) * 0.5, (sy - py0) * 0.5
    period = 1.08
    for idx in range(3):
        t_r = play_t - idx * (period / 3.0)
        if t_r >= 0.0:
            u = (t_r % period) / period
            rad_x = (7.0 + 124.0 * ease_out_cubic(u)) * 0.5
            alpha = int(((1.0 - u) ** 1.65) * 145)
            if alpha > 3:
                col = (255, 92, 156) if idx == 1 else (106, 228, 255)
                rd.ellipse([lx - rad_x, ly - rad_x * 0.56, lx + rad_x, ly + rad_x * 0.56], outline=col + (alpha,), width=1)
    return ref.resize((ew, eh), RESAMPLE_BILINEAR)


# ---------------- Build the full blue scene -> apply dense ASCII shader ----------------
def _paint_blue_spines(draw, x0, y0, x1, y1, dim=1.0):
    palettes = [
        (22, 42, 92),    # Midnight navy
        (30, 62, 134),   # Royal sapphire
        (24, 78, 128),   # Ocean teal-blue
        (38, 68, 118),   # Steel blue
        (32, 48, 114),   # Deep indigo-blue
        (28, 92, 148),   # Cool cerulean
        (44, 76, 132),   # Twilight slate-blue
    ]
    draw.rectangle([x0, y0, x1, y1], fill=(5, 9, 18))
    bx = x0 + 2
    while bx < x1 - 6:
        sw = random.randint(8, 12)
        if bx + sw > x1:
            sw = x1 - bx
        base = random.choice(palettes)
        top_drop = random.randint(0, 6)
        lamp_w = clamp(1.0 - abs((bx + sw * 0.5) - LAMP_CX) / 280.0) ** 1.65
        has_top = random.random() < 0.60
        has_bot = random.random() < 0.60

        for ix in range(1, sw):
            u = ix / float(max(1, sw - 1))
            curve = (0.55 + 0.65 * math.sin(u * math.pi)) * dim
            cr = min(255, int((base[0] + lamp_w * 28) * curve))
            cg = min(255, int((base[1] + lamp_w * 64) * curve))
            cb = min(255, int((base[2] + lamp_w * 92) * curve))
            draw.line([(bx + ix, y0 + top_drop), (bx + ix, y1 - 1)], fill=(cr, cg, cb), width=1)

        if has_top:
            ty = y0 + top_drop + int((y1 - y0) * 0.16)
            draw.line([(bx + 1, ty), (bx + sw - 1, ty)], fill=(min(255, int(112 * dim)), min(255, int(196 * dim)), min(255, int(242 * dim))), width=2)
        if has_bot:
            by = y0 + int((y1 - y0) * 0.82)
            draw.line([(bx + 1, by), (bx + sw - 1, by)], fill=(min(255, int(92 * dim)), min(255, int(172 * dim)), min(255, int(228 * dim))), width=2)

        # Soft shadows above and below the shelf
        for dy in range(10):
            s = (dy / 10.0)
            draw.line([(bx, y0 + dy), (bx + sw, y0 + dy)], fill=(int(6 * s), int(10 * s), int(20 * s)))
        draw.line([(bx, y0), (bx, y1)], fill=(4, 8, 16), width=1)
        bx += sw + 1


def _paint_blue_beam(draw, x0, y0, x1, y1, dim=1.0):
    for yy in range(y0, y1):
        u = (yy - y0) / float(max(1, y1 - y0 - 1))
        hi = 1.48 if u < 0.22 else (0.72 if u > 0.82 else 1.0)
        draw.line([(x0, yy), (x1, yy)], fill=(int(34 * hi * dim), int(62 * hi * dim), int(106 * hi * dim)))
    draw.line([(x0, y0), (x1, y0)], fill=(int(108 * dim), int(188 * dim), int(238 * dim)), width=2)


def build_static_scene():
    # Step 1: Draw the entire blue scene in color with rich lighting and shadows
    scene = Image.new("RGB", (W, H), (10, 18, 34))
    draw = ImageDraw.Draw(scene)

    # Wavy blue curtain/wall on the left (x = 0..108)
    for x in range(108):
        fold = 0.50 + 0.50 * math.sin(x * 0.115 + 0.5)
        for y in range(0, 448, 4):
            v_f = 0.78 + 0.22 * (1.0 - y / 448.0)
            draw.line([(x, y), (x, y + 3)], fill=(int(24 * fold * v_f), int(54 * fold * v_f), int(112 * fold * v_f)))

    # Two-tier framed blue bookshelf/vinyl alcove (x = 108..540)
    _paint_blue_beam(draw, 108, 0, W, 24, dim=0.82)
    _paint_blue_spines(draw, 108, 24, W, 138, dim=0.82)
    _paint_blue_beam(draw, 108, 138, W, 162, dim=0.98)
    _paint_blue_spines(draw, 108, 162, W, 288, dim=1.12)
    _paint_blue_beam(draw, 108, 288, W, 316, dim=1.08)

    # Blue wall/cabinet below the shelf (y = 316..448)
    for y in range(316, 448):
        vy = (y - 316) / 132.0
        for x in range(W):
            fold = 0.76 + 0.24 * math.sin(x * 0.085)
            scene.putpixel((x, y), (int(20 * fold * (1.0 - 0.18 * vy)), int(40 * fold * (1.0 - 0.18 * vy)), int(78 * fold * (1.0 - 0.16 * vy))))

    # Full-perspective blue wooden table (y = 446..960)
    for y in range(446, H):
        t = (y - 446) / float(H - 446)
        fade = 1.0 - 0.34 * (t ** 1.15)
        wave_y = 0.85 + 0.15 * math.sin(y * 0.09)
        draw.line([(0, y), (W, y)], fill=(int(18 * wave_y * fade), int(38 * wave_y * fade), int(72 * wave_y * fade)))

    for px in range(-80, W + 120, 72):
        draw.line([(270 + (px - 270) * 0.56, 446), (px, H)], fill=(8, 18, 36), width=3)
        draw.line([(270 + (px - 270) * 0.56 + 3, 446), (px + 3, H)], fill=(38, 76, 128), width=2)

    for k in range(36):
        gy = 452 + int((k / 36.0) ** 1.2 * (H - 458))
        draw.line([(0, gy), (W, gy)], fill=(26, 54, 96), width=1)

    # Wide blue-cyan lamp glow across the wall, books, and entire table
    add_radial_glow(scene, LAMP_CX, LAMP_CY, 330, (66, 178, 245), strength=0.58, power=2.0)
    add_radial_glow(scene, LAMP_CX, LAMP_CY, 160, (148, 232, 255), strength=0.52, power=1.9)
    add_radial_glow(scene, CX_REC, CY_REC + RY + 18, 250, (52, 168, 238), strength=0.42, power=2.1)
    add_radial_glow(scene, 405, 765, 220, (44, 140, 212), strength=0.28, power=2.2)

    # Deck body (blue-steel base, designed to look good through the ASCII shader)
    dx0, dy0, dx1, dy1 = DECK_BOX
    draw.rounded_rectangle([dx0, dy0, dx1, dy1], radius=7, fill=(22, 38, 68), outline=(78, 134, 192), width=2)

    # Planter and green-teal plant with pink-magenta flowers on the left
    stems = [
        [(56, 370), (30, 326), (6, 286)], [(60, 370), (38, 322), (20, 280)],
        [(64, 370), (46, 316), (36, 268)], [(68, 370), (56, 312), (48, 264)],
        [(70, 370), (68, 312), (66, 266)], [(74, 370), (80, 316), (88, 270)],
        [(78, 370), (90, 320), (102, 276)], [(80, 370), (102, 326), (120, 288)],
        [(82, 370), (106, 336), (132, 306)], [(58, 372), (28, 344), (10, 324)],
        [(78, 372), (104, 348), (126, 332)], [(66, 370), (56, 334), (44, 298)],
        [(72, 370), (86, 334), (104, 304)],
    ]
    flower_tips = []
    for p0, p1, p2 in stems:
        pts = [((1 - t) ** 2 * p0[0] + 2 * (1 - t) * t * p1[0] + t ** 2 * p2[0],
                (1 - t) ** 2 * p0[1] + 2 * (1 - t) * t * p1[1] + t ** 2 * p2[1])
               for s in range(18) for t in (s / 17.0,)]
        draw.line(pts, fill=(28, 152, 134), width=5)
        for idx_l in (6, 11):
            lx, ly = pts[idx_l]
            side = random.choice([-1, 1])
            draw.polygon([(lx, ly), (lx + side * 7, ly - 6), (lx + side * 12, ly - 4), (lx + side * 6, ly + 2)], fill=(46, 184, 152))
        flower_tips.append(p2)

    for fx, fy in flower_tips:
        add_radial_glow(scene, fx, fy, 18, (250, 66, 144), strength=0.65, power=2.0)
        draw.ellipse([fx - 6, fy - 6, fx + 6, fy + 6], fill=(248, 86, 156))

    # Blue ceramic planter
    for py in range(368, 442):
        t = (py - 368) / 74.0
        lx, rx = int(30 + 10 * t), int(112 - 10 * t)
        for px in range(lx, rx):
            shade = 0.45 + 0.85 * (((px - lx) / max(1, rx - lx)) ** 1.25)
            scene.putpixel((px, py), (min(255, int(46 * shade)), min(255, int(74 * shade)), min(255, int(138 * shade))))
    draw.ellipse([28, 360, 114, 378], fill=(16, 24, 44), outline=(88, 134, 194), width=2)

    # Coffee mug (blue ceramic shading that stands out through the ASCII shader)
    draw.arc([MUG_X0 - 16, MUG_Y0 + 10, MUG_X0 + 12, MUG_Y0 + 42], start=88, end=272, fill=(84, 146, 206), width=6)
    for x in range(MUG_X0, MUG_X0 + MUG_W):
        shade = 0.46 + 0.82 * (((x - MUG_X0) / float(MUG_W)) ** 1.35)
        draw.line([(x, MUG_Y0 + 2), (x, MUG_Y0 + MUG_H)], fill=(int(42 * shade), int(76 * shade), int(128 * shade)), width=1)
    draw.ellipse([MUG_X0, MUG_Y0 - 5, MUG_X0 + MUG_W, MUG_Y0 + 9], fill=(18, 22, 38), outline=(124, 198, 242), width=2)

    # Obsidian-blue lamp base
    draw.polygon([(388, 430), (522, 430), (532, 444), (382, 444)], fill=(36, 62, 102))
    draw.rectangle([384, 442, 528, 458], fill=(22, 38, 66))
    draw.polygon([(402, 408), (510, 408), (518, 430), (394, 430)], fill=(54, 96, 152))
    draw.rectangle([394, 424, 518, 434], fill=(24, 44, 74))

    # Step 2: Apply a seamless dense 6x8 ASCII shader over the entire scene (table, bookshelf, wall, planter, deck, and mug)
    f_grid = load_mono_font(8, bold=True)
    f_tiny = load_mono_font(9, bold=False)
    f_small = load_mono_font(10, bold=True)
    f_lbl = load_mono_font(8, bold=True)

    skip_boxes = [
        VU_BOX,
        DIAL_BOX,
        (TIMER_BOXES[0][0], TIMER_BOXES[0][1], TIMER_BOXES[0][2], TIMER_BOXES[0][3]),
        (TIMER_BOXES[1][0], TIMER_BOXES[1][1], TIMER_BOXES[1][2], TIMER_BOXES[1][3]),
        (TIMER_BOXES[2][0], TIMER_BOXES[2][1], TIMER_BOXES[2][2], TIMER_BOXES[2][3]),
        PROG_BAR,
    ]
    bg = apply_dense_ascii_shader(scene, f_grid, skip_boxes=skip_boxes)

    # Soft CRT glow over the entire ASCII-shaded scene (applied once at startup -> zero FPS cost)
    bloom = bg.filter(ImageFilter.GaussianBlur(radius=1.7)).point(lambda p: int(p * 0.24))
    bg = ImageChops.add(bg, bloom)
    draw = ImageDraw.Draw(bg)

    # Step 3: Add clean hardware details and focal highlights
    # Bright flower tips (shimmering magenta accents over the ASCII plant)
    for fx, fy in flower_tips:
        for k in range(5):
            ang = k * math.tau / 5.0
            draw.ellipse([fx + math.cos(ang) * 3.8 - 2.3, fy + math.sin(ang) * 3.4 - 2.3,
                          fx + math.cos(ang) * 3.8 + 2.3, fy + math.sin(ang) * 3.4 + 2.3], fill=(248, 80, 150))
        draw.ellipse([fx - 2.0, fy - 2.0, fx + 2.0, fy + 2.0], fill=(255, 224, 240))

    # Clean rim of the coffee mug and coffee inside
    draw.ellipse([MUG_X0, MUG_Y0 - 5, MUG_X0 + MUG_W, MUG_Y0 + 9], fill=(14, 16, 26), outline=(126, 202, 242), width=2)
    draw.arc([MUG_X0 + 6, MUG_Y0 - 2, MUG_X0 + MUG_W - 6, MUG_Y0 + 6], start=205, end=330, fill=(154, 222, 248), width=1)

    # Three delicate magenta petals scattered on the table
    for px_f, py_f, ang_f in ((136, 796, 22), (160, 822, -36), (436, 756, 18)):
        add_radial_glow(bg, px_f, py_f, 11, (248, 66, 138), strength=0.30, power=2.0)
        p_ov = Image.new("RGBA", (24, 24), (0, 0, 0, 0))
        pd = ImageDraw.Draw(p_ov)
        pd.ellipse([6, 9, 18, 15], fill=(240, 74, 142, 235))
        pd.ellipse([9, 10, 16, 13], fill=(255, 168, 206, 220))
        paste_rgba_clipped(bg, p_ov.rotate(ang_f, resample=RESAMPLE_BICUBIC), px_f - 12, py_f - 12)

    # Deck bezel border, screws, three OLED timer frames, and progress track
    draw.rounded_rectangle([dx0, dy0, dx1, dy1], radius=7, outline=(82, 138, 192), width=2)
    for sx, sy in ((dx0 + 6, dy0 + 6), (dx1 - 6, dy0 + 6), (dx0 + 6, dy1 - 6), (dx1 - 6, dy1 - 6)):
        draw.ellipse([sx - 2, sy - 2, sx + 2, sy + 2], fill=(44, 66, 98), outline=(126, 178, 224))
    for tx0, ty0, tx1, ty1, label in TIMER_BOXES:
        draw.rounded_rectangle([tx0, ty0, tx1, ty1], radius=3, fill=(6, 12, 22), outline=(66, 124, 168), width=1)
        draw.line([(tx0 + 2, ty0 + 1), (tx1 - 2, ty0 + 1)], fill=(36, 82, 118), width=1)
        draw_centered_text(draw, (tx0 + tx1) / 2, ty0 + 9, label, f_lbl, (132, 198, 236))
    draw.rectangle(list(PROG_BAR), fill=(16, 28, 48))

    # Arctic pearl globe lamp (smooth 3D sphere with a subtle surrounding glow)
    add_radial_glow(bg, LAMP_CX, LAMP_CY, 104, (118, 222, 255), strength=0.38, power=2.2)
    sphere = Image.new("RGBA", (LAMP_R * 2 + 4, LAMP_R * 2 + 4), (0, 0, 0, 0))
    sp = sphere.load()
    l_vec = (-0.22, -0.32, 0.92)
    l_norm = math.sqrt(sum(c * c for c in l_vec))
    l_vec = tuple(c / l_norm for c in l_vec)
    for y in range(sphere.height):
        dy = (y - (LAMP_R + 2)) / LAMP_R
        for x in range(sphere.width):
            dx = (x - (LAMP_R + 2)) / LAMP_R
            rr = dx * dx + dy * dy
            if rr <= 1.0:
                dz = math.sqrt(1.0 - rr)
                diff = max(0.0, dx * l_vec[0] + dy * l_vec[1] + dz * l_vec[2])
                spec, fresnel = diff ** 10.0, (1.0 - dz) ** 2.4
                lit = clamp(0.20 + 0.86 * (diff ** 1.12)) * (0.97 + 0.03 * math.sin(y * 1.55))
                sp[x, y] = (
                    int(clamp(0.10 + 0.44 * lit + 0.48 * spec + 0.14 * fresnel) * 255),
                    int(clamp(0.24 + 0.66 * lit + 0.40 * spec + 0.24 * fresnel) * 255),
                    int(clamp(0.38 + 0.62 * lit + 0.30 * spec + 0.28 * fresnel) * 255),
                    int(clamp((1.0 - math.sqrt(rr)) * 26.0) * 235),
                )
    bg.paste(sphere, (LAMP_CX - LAMP_R - 2, LAMP_CY - LAMP_R - 2), sphere)

    # Thick front edge of the platter + two rows of dense cyan ASCII strobe numbers/symbols
    rim_top = [(CX_REC + RX * math.cos(math.pi * i / 90.0), CY_REC + RY * math.sin(math.pi * i / 90.0)) for i in range(91)]
    rim_bot = [(x, y + RIM_DEPTH) for x, y in rim_top]
    draw.polygon(rim_top + rim_bot[::-1], fill=(6, 10, 18))
    draw.arc([CX_REC - RX, CY_REC - RY, CX_REC + RX, CY_REC + RY], start=180, end=360, fill=(88, 186, 236), width=2)
    draw.line(rim_top, fill=(52, 154, 206), width=1)
    for row_dy, mul in ((2, 0.95), (10, 0.65)):
        for i in range(1, 74):
            th = math.pi * (i / 74.0)
            gk = (0.35 + 0.65 * math.sin(th)) * mul
            draw.text((CX_REC + RX * math.cos(th) - 3, CY_REC + RY * math.sin(th) + row_dy),
                      random.choice("0123456789=|*+:-~#"), font=f_tiny, fill=(int(78 * gk), int(226 * gk), int(255 * gk)))

    # "33" RPM button
    add_radial_glow(bg, 44, 710, 26, (72, 212, 255), strength=0.34, power=2.0)
    draw.ellipse([28, 694, 60, 726], fill=(10, 18, 30), outline=(92, 192, 240), width=2)
    draw_centered_text(draw, 44, 710, "33", f_small, (168, 242, 255))

    # Tonearm pivot pedestal and outer armrest cradle
    add_radial_glow(bg, PIVOT_X, PIVOT_Y, 40, (84, 196, 255), strength=0.26, power=2.1)
    draw.ellipse([PIVOT_X - 22, PIVOT_Y - 20, PIVOT_X + 22, PIVOT_Y + 22], fill=(16, 26, 42), outline=(96, 160, 208), width=2)
    draw.ellipse([PIVOT_X - 16, PIVOT_Y - 14, PIVOT_X + 16, PIVOT_Y + 16], fill=(22, 36, 56), outline=(148, 218, 250), width=1)

    rest_x, rest_y = get_parked_stylus_world()
    rx_i, ry_i = int(round(rest_x)), int(round(rest_y))
    add_radial_glow(bg, rx_i, ry_i + 12, 20, (82, 192, 246), strength=0.24, power=2.2)
    draw.ellipse([rx_i - 10, ry_i + 12, rx_i + 10, ry_i + 20], fill=(16, 28, 44), outline=(88, 164, 212), width=1)
    draw.line([(rx_i, ry_i + 2), (rx_i, ry_i + 16)], fill=(126, 194, 232), width=3)
    draw.arc([rx_i - 8, ry_i - 5, rx_i + 8, ry_i + 8], start=10, end=170, fill=(182, 236, 255), width=2)

    # Subtle cinematic vignette (keeping the blue ASCII texture beneath the table alive)
    v_small = Image.new("L", (W // 4, H // 4), 255)
    vp = v_small.load()
    for y in range(H // 4):
        ny = (y - H / 8.0) / (H / 8.0)
        for x in range(W // 4):
            nx = (x - W / 8.0) / (W / 8.0)
            vp[x, y] = int(clamp(1.0 - 0.36 * smooth(0.60, 1.32, math.hypot(nx * 0.90, ny * 0.94))) * 255)
    return ImageChops.multiply(bg, v_small.resize((W, H), RESAMPLE_BILINEAR).convert("RGB"))


# ---------------- Analog VU meter and circular seconds dial ----------------
def build_vu_meter_base():
    vx0, vy0, vx1, vy1 = VU_BOX
    vw, vh = vx1 - vx0, vy1 - vy0
    ss = 2
    img = Image.new("RGB", (vw * ss, vh * ss), (8, 14, 24))
    d = ImageDraw.Draw(img)
    px = img.load()
    for y in range(vh * ss):
        ny = (y - vh * ss * 0.42) / (vh * ss)
        for x in range(vw * ss):
            nx = (x - vw * ss * 0.5) / (vw * ss * 0.62)
            lit = clamp(1.0 - math.hypot(nx, ny * 1.15)) ** 1.5
            red_glow = clamp(1.0 - math.hypot((x - vw * ss * 0.80) / (vw * ss * 0.28), (y - vh * ss * 0.40) / (vh * ss * 0.45))) ** 1.8
            px[x, y] = (
                min(255, int(10 + 22 * lit + 46 * red_glow)),
                min(255, int(18 + 48 * lit + 10 * red_glow)),
                min(255, int(30 + 72 * lit + 34 * red_glow)),
            )

    d.rounded_rectangle([0, 0, vw * ss - 1, vh * ss - 1], radius=10, outline=(86, 138, 178), width=3)
    pcx, pcy, r_arc = (vw * ss) / 2.0, vh * ss * 1.18, vh * ss * 0.90
    a_min, a_max = -132.0, -48.0
    a_zero = a_min + (a_max - a_min) * 0.72
    arc_box = [pcx - r_arc, pcy - r_arc, pcx + r_arc, pcy + r_arc]
    d.arc(arc_box, start=a_min, end=a_zero, fill=(148, 228, 255), width=4)
    d.arc(arc_box, start=a_zero, end=a_max, fill=(255, 76, 142), width=6)

    f_tick, f_vu = load_mono_font(11, bold=True), load_mono_font(19, bold=True)
    for i in range(21):
        u = i / 20.0
        ang = math.radians(a_min + (a_max - a_min) * u)
        major = (i % 4 == 0)
        d.line([(pcx + math.cos(ang) * (r_arc - (13 if major else 7)), pcy + math.sin(ang) * (r_arc - (13 if major else 7))),
                (pcx + math.cos(ang) * (r_arc + 2), pcy + math.sin(ang) * (r_arc + 2))],
               fill=(255, 96, 158) if u > 0.72 else (186, 236, 255), width=3 if major else 2)
    for u, txt in ((0.00, "-20"), (0.20, "-10"), (0.38, "-7"), (0.54, "-3"), (0.72, "0"), (0.86, "+1"), (1.00, "+3")):
        ang = math.radians(a_min + (a_max - a_min) * u)
        draw_centered_text(d, pcx + math.cos(ang) * (r_arc - 25), pcy + math.sin(ang) * (r_arc - 25), txt, f_tick,
                           (255, 114, 168) if u > 0.72 else (194, 238, 255))

    draw_centered_text(d, pcx, vh * ss * 0.63, "VU", f_vu, (144, 224, 252))
    draw_centered_text(d, pcx, vh * ss * 0.79, "dB", f_tick, (98, 162, 198))
    draw_centered_text(d, 42, 23, "PEAK", f_tick, (124, 152, 180))

    sheen = Image.new("RGBA", (vw * ss, vh * ss), (0, 0, 0, 0))
    ImageDraw.Draw(sheen).polygon([(0, 0), (vw * ss, 0), (vw * ss, 20), (0, 50)], fill=(195, 238, 255, 24))
    img = Image.alpha_composite(img.convert("RGBA"), sheen).convert("RGB")
    return img.resize((vw, vh), RESAMPLE_LANCZOS), (pcx, pcy, r_arc, a_min, a_max)


def build_analog_dial_base():
    x0, y0, x1, y1 = DIAL_BOX
    dw, dh = x1 - x0, y1 - y0
    ss = 2
    img = Image.new("RGB", (dw * ss, dh * ss), (11, 15, 23))
    d = ImageDraw.Draw(img)
    cx, cy, rad = (dw * ss) / 2.0, (dh * ss) / 2.0, min(dw, dh) * ss * 0.46
    d.ellipse([cx - rad, cy - rad, cx + rad, cy + rad], fill=(9, 15, 25), outline=(96, 156, 196), width=3)
    d.ellipse([cx - rad + 5, cy - rad + 5, cx + rad - 5, cy + rad - 5], outline=(42, 74, 104), width=2)
    for k in range(60):
        ang = math.tau * k / 60.0 - math.pi / 2.0
        major = (k % 5 == 0)
        d.line([(cx + math.cos(ang) * (rad - (13 if major else 8)), cy + math.sin(ang) * (rad - (13 if major else 8))),
                (cx + math.cos(ang) * (rad - 4), cy + math.sin(ang) * (rad - 4))],
               fill=(168, 232, 255) if major else (68, 114, 146), width=3 if major else 1)
    draw_centered_text(d, cx, cy + 18, "SEC", load_mono_font(11, bold=True), (104, 166, 204))
    return img.resize((dw, dh), RESAMPLE_LANCZOS), (cx, cy, rad)


# ---------------- Dense seamless ASCII vinyl disc ----------------
def build_vinyl_texture():
    sz = DISC_TEX_SIZE
    cx = cy = sz / 2.0
    disc = Image.new("RGB", (sz, sz), (6, 10, 18))
    draw = ImageDraw.Draw(disc)
    dp = disc.load()

    for y in range(sz):
        dy = y - cy
        for x in range(sz):
            dx = x - cx
            r = math.hypot(dx, dy)
            if r <= DISC_R:
                if r <= LABEL_R:
                    th = math.atan2(dy, dx)
                    rn = r / LABEL_R
                    blade = smooth(-0.18, 0.18, math.sin(2.0 * th + 2.45 * (rn ** 1.12)))
                    rad_lit = 0.88 + 0.18 * math.sin(rn * math.pi)
                    edge = 1.0 - 0.30 * smooth(0.90, 1.0, rn)
                    dp[x, y] = (
                        int(clamp((242 * (1 - blade) + 136 * blade) * rad_lit * edge / 255.0) * 255),
                        int(clamp((46 * (1 - blade) + 232 * blade) * rad_lit * edge / 255.0) * 255),
                        int(clamp((118 * (1 - blade) + 255 * blade) * rad_lit * edge / 255.0) * 255),
                    )
                else:
                    g = int(10 + 20 * (0.5 + 0.5 * math.sin(r * 0.88)))
                    dp[x, y] = (g, g + 4, g + 12)

    draw.ellipse([cx - LABEL_R, cy - LABEL_R, cx + LABEL_R, cy + LABEL_R], outline=(156, 230, 255), width=2)
    f_groove = load_mono_font(8, bold=True)
    cell, base_cache, rot_cache = 24, {}, {}

    def get_glyph(ch, deg):
        deg_bin = (int(round(deg / 3.0)) * 3) % 360
        key = (ch, deg_bin)
        if key not in rot_cache:
            if ch not in base_cache:
                im = Image.new("L", (cell, cell), 0)
                draw_centered_text(ImageDraw.Draw(im), cell / 2.0, cell / 2.0, ch, f_groove, 255)
                base_cache[ch] = im
            rot_cache[key] = base_cache[ch].rotate(deg_bin, resample=RESAMPLE_BICUBIC, expand=False)
        return rot_cache[key]

    def stamp_char(ch, px, py, deg, color):
        disc.paste(color, (int(round(px - cell / 2)), int(round(py - cell / 2))), get_glyph(ch, deg))

    # Seamless dense concentric blue-silver ASCII numbers and symbols
    r = LABEL_R + 7.5
    while r < DISC_R - 6.0:
        n_ch = max(20, int((math.tau * r) / 5.4))
        step = math.tau / n_ch
        offset, ring_bright = random.random() * math.tau, random.uniform(0.66, 1.0)
        for i in range(n_ch):
            ch = random.choice(GROOVE_ASCII)
            a = offset + i * step
            lum = int((145 + 80 * (0.5 + 0.5 * math.sin(a * 3.0 + r * 0.12))) * ring_bright)
            stamp_char(ch, cx + r * math.cos(a), cy + r * math.sin(a), -(math.degrees(a) + 90.0),
                       (int(lum * 0.80), int(lum * 0.94), min(255, int(lum * 1.10))))
        r += 7.2

    # Dense fine ASCII numbers inside the label
    for lr_i in (20, 32, 44, 56):
        n_ch = max(12, int((math.tau * lr_i) / 5.4))
        step, offset = math.tau / n_ch, random.random() * math.tau
        for i in range(n_ch):
            ch = random.choice(LABEL_ASCII)
            a = offset + i * step
            blade = math.sin(2.0 * a + 2.45 * ((lr_i / LABEL_R) ** 1.12))
            stamp_char(ch, cx + lr_i * math.cos(a), cy + lr_i * math.sin(a), -(math.degrees(a) + 90.0),
                       (14, 28, 56) if blade > 0 else (248, 252, 255))

    draw.ellipse([cx - 7, cy - 7, cx + 7, cy + 7], fill=(20, 32, 52), outline=(228, 246, 255), width=2)
    draw.ellipse([cx - 3, cy - 3, cx + 3, cy + 3], fill=(240, 252, 255))
    return disc


def build_platter_lighting_and_mask():
    ew, eh = RX * 2, RY * 2
    dm = Image.new("L", (ew * 2, eh * 2), 0)
    ImageDraw.Draw(dm).ellipse([0, 0, ew * 2 - 1, eh * 2 - 1], fill=255)
    disc_mask = dm.resize((ew, eh), RESAMPLE_LANCZOS)

    sheen, gloss = Image.new("RGB", (ew, eh), (0, 0, 0)), Image.new("RGB", (ew, eh), (0, 0, 0))
    sp, gp = sheen.load(), gloss.load()
    lr_norm = LABEL_R / DISC_R
    for y in range(eh):
        ny = (y - RY) / RY
        for x in range(ew):
            nx = (x - RX) / RX
            r = math.hypot(nx, ny)
            if r <= 1.02:
                if r <= lr_norm + 0.015:
                    sp[x, y] = (255, 252, 255)
                    if r > lr_norm - 0.05:
                        gp[x, y] = (28, 36, 62)
                else:
                    ang = math.atan2(ny, nx)
                    lamp_beam, opp_beam = math.cos(ang + 0.56) ** 5, math.cos(ang - 2.55) ** 4
                    rim_fall = 1.0 - 0.14 * smooth(0.84, 1.0, r)
                    sp[x, y] = (
                        int(clamp((0.28 + 0.36 * lamp_beam + 0.28 * opp_beam) * rim_fall) * 255),
                        int(clamp((0.38 + 0.56 * lamp_beam + 0.38 * opp_beam) * rim_fall) * 255),
                        int(clamp((0.48 + 0.68 * lamp_beam + 0.48 * opp_beam) * rim_fall) * 255),
                    )
                    g_val = (0.20 * lamp_beam + 0.10 * opp_beam) * smooth(lr_norm, 0.92, r)
                    gp[x, y] = (int(g_val * 124), int(g_val * 222), int(g_val * 255))
    return disc_mask, sheen, gloss


# ---------------- 3D brushed-cyan and holographic tonearm ----------------
def build_tonearm_sprites():
    sz, ss = ARM_PATCH_SIZE, 2
    cx = cy = (sz * ss) / 2.0
    layer = Image.new("RGBA", (sz * ss, sz * ss), (0, 0, 0, 0))
    d = ImageDraw.Draw(layer)
    sx_tip, sy_tip = STYLUS_LOCAL
    d_len = math.hypot(sx_tip, sy_tip)
    ux, uy = sx_tip / d_len, sy_tip / d_len
    px_n, py_n = -uy, ux

    def local_poly(coords, fill, outline=None, width=2):
        pts = [(cx + x * ss, cy + y * ss) for x, y in coords]
        d.polygon(pts, fill=fill)
        if outline:
            d.line(pts + [pts[0]], fill=outline, width=width * ss)

    d.line([(cx - ux * 36 * ss, cy - uy * 36 * ss), (cx, cy)], fill=(146, 204, 236, 235), width=5 * ss)
    local_poly([(ux * s_t + px_n * s_n, uy * s_t + py_n * s_n) for s_t, s_n in ((-36, -10), (-14, -10), (-14, 10), (-36, 10))],
               fill=(38, 62, 92, 235), outline=(196, 238, 255, 245), width=2)
    for rt in (-30, -25, -20):
        d.line([(cx + (ux * rt + px_n * 9) * ss, cy + (uy * rt + py_n * 9) * ss),
                (cx + (ux * rt - px_n * 9) * ss, cy + (uy * rt - py_n * 9) * ss)], fill=(134, 204, 242, 210), width=ss)

    pts = catmull_rom_open([(0.0, 0.0), (-8.0, 31.0), (-23.0, 65.0), (-38.0, 98.0), (-46.0, 121.0), (-48.0, 133.0)], samples=12)
    left_rail, right_rail, spec_rail = [], [], []
    for i, (lx, ly) in enumerate(pts):
        nxt, prv = pts[min(len(pts) - 1, i + 1)], pts[max(0, i - 1)]
        tx, ty = nxt[0] - prv[0], nxt[1] - prv[1]
        ln = max(1e-5, math.hypot(tx, ty))
        nx, ny = -ty / ln, tx / ln
        left_rail.append((cx + (lx + nx * 4.2) * ss, cy + (ly + ny * 4.2) * ss))
        right_rail.append((cx + (lx - nx * 4.2) * ss, cy + (ly - ny * 4.2) * ss))
        spec_rail.append((cx + (lx + nx * 1.2) * ss, cy + (ly + ny * 1.2) * ss))

    d.polygon(left_rail + right_rail[::-1], fill=(56, 106, 152, 218))
    d.line(left_rail, fill=(214, 246, 255, 248), width=2 * ss)
    d.line(right_rail, fill=(92, 152, 224, 232), width=2 * ss)
    d.line(spec_rail, fill=(242, 252, 255, 195), width=ss)
    for i in range(6, len(pts) - 3, 7):
        d.line([left_rail[i], right_rail[i]], fill=(168, 226, 255, 180), width=ss)

    d.ellipse([cx + (-48 - 5) * ss, cy + (132 - 4) * ss, cx + (-48 + 5) * ss, cy + (132 + 4) * ss], fill=(82, 146, 196, 245), outline=(218, 248, 255, 255), width=ss)
    local_poly([(-55, 130), (-41, 135), (-48, 158), (-62, 153)], fill=(32, 54, 82, 238), outline=(208, 244, 255, 250), width=2)
    d.line([(cx - 50 * ss, cy + 135 * ss), (cx - 55 * ss, cy + 149 * ss)], fill=(142, 228, 255, 210), width=ss)
    d.line([(cx - 46 * ss, cy + 137 * ss), (cx - 51 * ss, cy + 151 * ss)], fill=(255, 108, 168, 200), width=ss)
    d.line([(cx - 42 * ss, cy + 141 * ss), (cx - 30 * ss, cy + 139 * ss), (cx - 27 * ss, cy + 145 * ss)], fill=(218, 246, 255, 245), width=2 * ss)

    d.ellipse([cx - 12 * ss, cy - 12 * ss, cx + 12 * ss, cy + 12 * ss], fill=(28, 46, 68, 248), outline=(208, 242, 255, 250), width=2 * ss)
    d.ellipse([cx - 6 * ss, cy - 6 * ss, cx + 6 * ss, cy + 6 * ss], fill=(64, 118, 162, 250), outline=(238, 250, 255, 255), width=ss)
    d.ellipse([cx - 2 * ss, cy - 2 * ss, cx + 2 * ss, cy + 2 * ss], fill=(255, 255, 255, 255))
    d.ellipse([cx + (sx_tip - 5) * ss, cy + (sy_tip - 5) * ss, cx + (sx_tip + 5) * ss, cy + (sy_tip + 5) * ss], fill=(255, 76, 146, 160))
    d.ellipse([cx + (sx_tip - 2.4) * ss, cy + (sy_tip - 2.4) * ss, cx + (sx_tip + 2.4) * ss, cy + (sy_tip + 2.4) * ss], fill=(255, 198, 224, 255))

    arm_small = layer.resize((sz, sz), RESAMPLE_LANCZOS)
    glow = arm_small.filter(ImageFilter.GaussianBlur(radius=3.5))
    glow.putalpha(glow.getchannel("A").point(lambda v: int(v * 0.52)))
    arm_rgba = Image.alpha_composite(glow, arm_small)

    sh_a = arm_small.getchannel("A").filter(ImageFilter.GaussianBlur(radius=3.8)).point(lambda v: int(v * 0.44))
    shadow_rgba = Image.new("RGBA", (sz, sz), (0, 2, 6, 0))
    shadow_rgba.putalpha(sh_a)
    return arm_rgba, shadow_rgba


# ---------------- Live animation + 21s 1080x1920 Reels export ----------------
class TurntableApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Instagram Reels (21s, 9:16) — Dense Blue ASCII Vinyl")
        self.root.configure(bg="#060912")
        self.root.resizable(False, False)

        scr_h = root.winfo_screenheight()
        self.disp_scale = min(1.0, (scr_h - 115.0) / float(H))
        self.disp_w = int(round(W * self.disp_scale))
        self.disp_h = int(round(H * self.disp_scale))

        print(f"Building full-scene dense blue ASCII-shader Reels ({EXPORT_W}x{EXPORT_H}, {int(EXPORT_SECONDS)}s)...")
        self.static_bg = build_static_scene()
        self.lamp_rgb, self.lamp_alpha = build_lamp_breath_sprite()
        self.black_frame = Image.new("RGB", (W, H), (4, 6, 12))
        self.vu_base, self.vu_geom = build_vu_meter_base()
        self.dial_base, self.dial_geom = build_analog_dial_base()
        self.vinyl_tex = build_vinyl_texture()
        self.disc_mask, self.sheen, self.gloss = build_platter_lighting_and_mask()
        self.arm_base, self.arm_shadow = build_tonearm_sprites()
        self.dust_motes = build_dust_motes()

        self.f_timer = load_mono_font(11, bold=True)
        self.px0, self.py0 = CX_REC - RX, CY_REC - RY
        self.ew, self.eh = RX * 2, RY * 2
        self.speed = SPIN_DEG_PER_SEC
        self.direction = -1.0
        self.glow_cache = {}
        self.photo = None

        self.canvas = tk.Canvas(root, width=self.disp_w, height=self.disp_h + STATUS_H, bg="#060912", highlightthickness=0, bd=0)
        self.canvas.pack()
        self.img_item = self.canvas.create_image(0, 0, anchor="nw")
        self.canvas.create_rectangle(0, self.disp_h, self.disp_w, self.disp_h + STATUS_H, fill="#0b111e", outline="")
        self.canvas.create_line(0, self.disp_h, self.disp_w, self.disp_h, fill="#244064", width=1)
        self.status_item = self.canvas.create_text(10, self.disp_h + STATUS_H // 2, text="", fill="#92def8", font=("Consolas", 8), anchor="w")

        self.reset_cue()

        root.bind("<space>", self.toggle_play)
        root.bind("<v>", self.save_reel_mp4)
        root.bind("<V>", self.save_reel_mp4)
        root.bind("<c>", self.reset_cue)
        root.bind("<C>", self.reset_cue)
        root.bind("<r>", self.reverse_dir)
        root.bind("<R>", self.reverse_dir)
        root.bind("<plus>", self.faster)
        root.bind("<equal>", self.faster)
        root.bind("<minus>", self.slower)
        root.bind("<g>", self.save_gif)
        root.bind("<G>", self.save_gif)
        root.bind("<s>", self.save_png)
        root.bind("<S>", self.save_png)
        root.bind("<q>", lambda e: root.destroy())
        root.bind("<Q>", lambda e: root.destroy())
        root.bind("<Escape>", lambda e: root.destroy())

        self.tick()

    def set_status(self, msg):
        self.canvas.itemconfig(self.status_item, text=msg)

    def reset_cue(self, _=None):
        self.state = "arm_in"
        self.total_t = 0.0
        self.play_t = 0.0
        self.angle = 0.0
        self.elapsed = 0.0
        self.lap_sec = 0.0
        self.angle_accum = 0.0
        self.vu_level = 0.0
        self.ripple_t = -1.0
        self.last_time = time.perf_counter()
        self.set_status("◌ cueing... [V] Save 21s MP4  [S] Cover PNG  [C] Replay")

    def compute_arm_pose(self, state, total_t):
        if state == "arm_in":
            if total_t <= T_ARM_START:
                return PARK_SWING_DEG, 0.0
            if total_t <= T_LIFT_END:
                return PARK_SWING_DEG, ease_out_cubic((total_t - T_ARM_START) / (T_LIFT_END - T_ARM_START))
            if total_t <= T_SWING_END:
                return PARK_SWING_DEG * (1.0 - ease_in_out_cubic((total_t - T_LIFT_END) / (T_SWING_END - T_LIFT_END))), 1.0
            return 0.0, 1.0 - ease_in_out_cubic((total_t - T_SWING_END) / max(0.01, T_DROP_END - T_SWING_END))
        return 0.0, 0.0

    def _get_glow_timer(self, text, color, glow_col, bw, bh):
        key = (text, color)
        if key not in self.glow_cache:
            if len(self.glow_cache) > 140:
                self.glow_cache.clear()
            m = Image.new("L", (bw, bh), 0)
            draw_centered_text(ImageDraw.Draw(m), bw / 2, bh / 2, text, self.f_timer, 255)
            g_a = m.filter(ImageFilter.GaussianBlur(radius=2.0)).point(lambda v: min(255, int(v * 0.95)))
            layer = Image.new("RGBA", (bw, bh), glow_col + (0,))
            layer.putalpha(g_a)
            sharp = Image.new("RGBA", (bw, bh), color + (0,))
            sharp.putalpha(m)
            self.glow_cache[key] = Image.alpha_composite(layer, sharp)
        return self.glow_cache[key]

    def _draw_vu_meter(self, frame, vu_level, is_active):
        vx0, vy0, vx1, vy1 = VU_BOX
        vw, vh = vx1 - vx0, vy1 - vy0
        ss = 2
        pcx, pcy, r_arc, a_min, a_max = self.vu_geom
        ang = math.radians(a_min + (a_max - a_min) * clamp(vu_level))

        meter = self.vu_base.copy()
        ov = Image.new("RGBA", (vw * ss, vh * ss), (0, 0, 0, 0))
        od = ImageDraw.Draw(ov)

        peak_on = is_active and vu_level >= 0.72
        if peak_on:
            od.ellipse([6, 10, 32, 36], fill=(255, 62, 134, 115))
            od.ellipse([13, 17, 25, 29], fill=(255, 112, 174, 255))
        else:
            od.ellipse([13, 17, 25, 29], fill=(56, 30, 48, 220))

        tip_r = r_arc - 4
        tx, ty = pcx + math.cos(ang) * tip_r, pcy + math.sin(ang) * tip_r
        bx, by = pcx + math.cos(ang) * 18, pcy + math.sin(ang) * 18
        od.line([(bx + 3, by + 3), (tx + 3, ty + 3)], fill=(6, 10, 18, 145), width=4)
        od.line([(bx, by), (tx, ty)], fill=(255, 128, 178, 255) if peak_on else (228, 248, 255, 255), width=3)
        od.ellipse([pcx - 16, pcy - 16, pcx + 16, pcy + 16], fill=(32, 48, 68, 255), outline=(146, 214, 244, 255), width=2)

        ov_s = ov.resize((vw, vh), RESAMPLE_BILINEAR)
        meter.paste(ov_s, (0, 0), ov_s)
        frame.paste(meter, (vx0, vy0))

    def _draw_analog_dial(self, frame, elapsed_sec):
        x0, y0, x1, y1 = DIAL_BOX
        dw, dh = x1 - x0, y1 - y0
        ss = 2
        cx, cy, rad = self.dial_geom
        sec_ang = math.tau * ((elapsed_sec % 60.0) / 60.0) - math.pi / 2.0

        dial = self.dial_base.copy()
        ov = Image.new("RGBA", (dw * ss, dh * ss), (0, 0, 0, 0))
        od = ImageDraw.Draw(ov)
        od.line([(cx - math.cos(sec_ang) * 10, cy - math.sin(sec_ang) * 10),
                 (cx + math.cos(sec_ang) * (rad - 11), cy + math.sin(sec_ang) * (rad - 11))],
                fill=(255, 86, 148, 255), width=3)
        od.ellipse([cx - 5, cy - 5, cx + 5, cy + 5], fill=(208, 242, 255, 255))

        ov_s = ov.resize((dw, dh), RESAMPLE_BILINEAR)
        dial.paste(ov_s, (0, 0), ov_s)
        frame.paste(dial, (x0, y0))

    def _draw_timers_and_progress(self, frame, elapsed_sec, lap_sec):
        remain = max(0.0, TRACK_LENGTH_SEC - elapsed_sec)
        for (tx0, ty0, tx1, ty1, _), text, col, gcol in (
            (TIMER_BOXES[0], fmt_mmss(elapsed_sec), (126, 238, 255), (42, 198, 248)),
            (TIMER_BOXES[1], f"-{fmt_mmss(remain)}", (198, 218, 255), (104, 152, 245)),
            (TIMER_BOXES[2], fmt_lap(lap_sec), (255, 134, 186), (236, 56, 128)),
        ):
            stamp = self._get_glow_timer(text, col, gcol, tx1 - tx0, ty1 - ty0 - 14)
            frame.paste(stamp, (tx0, ty0 + 13), stamp)

        px0, py0, px1, py1 = PROG_BAR
        prog_w = int((px1 - px0) * clamp(elapsed_sec / TRACK_LENGTH_SEC))
        if prog_w > 0:
            d = ImageDraw.Draw(frame)
            for xx in range(prog_w):
                u = xx / max(1, px1 - px0)
                d.line([(px0 + xx, py0), (px0 + xx, py1)], fill=(int(78 + 177 * u), int(226 - 144 * u), int(255 - 109 * u)))
            d.ellipse([px0 + prog_w - 2, py0 - 1, px0 + prog_w + 2, py1 + 1], fill=(242, 250, 255))

    def _draw_stylus_fx(self, frame, ripple_t, glow_k):
        sx, sy = get_play_stylus_world()
        if glow_k > 0.01:
            add_radial_glow(frame, sx, sy, 14, (255, 86, 148), strength=0.45 * glow_k, power=2.0)
        if 0.0 <= ripple_t <= 0.70:
            u = ripple_t / 0.70
            rad_x = 4.0 + 34.0 * ease_out_cubic(u)
            alpha = int((1.0 - u) * 235)
            ov = Image.new("RGBA", (96, 68), (0, 0, 0, 0))
            od = ImageDraw.Draw(ov)
            od.ellipse([48 - rad_x, 34 - rad_x * 0.56, 48 + rad_x, 34 + rad_x * 0.56], outline=(168, 236, 255, alpha), width=2)
            od.ellipse([48 - rad_x * 0.55, 34 - rad_x * 0.31, 48 + rad_x * 0.55, 34 + rad_x * 0.31], outline=(255, 96, 158, int(alpha * 0.85)), width=2)
            paste_rgba_clipped(frame, ov, sx - 48, sy - 34)

    def render_frame(self, total_t, play_t, angle, swing_deg, lift, elapsed_sec, lap_sec, vu_level, is_active, ripple_t=-1.0, glow_k=0.0, fade_k=1.0):
        frame = self.static_bg.copy()
        draw_dust_and_breathing_lamp(frame, self.lamp_rgb, self.lamp_alpha, self.dust_motes, total_t)

        rotated = self.vinyl_tex.rotate(angle, resample=RESAMPLE_BILINEAR, expand=False)
        ell = rotated.resize((self.ew, self.eh), resample=RESAMPLE_BILINEAR)
        ell = ImageChops.multiply(ell, self.sheen)
        ell = ImageChops.add(ell, self.gloss)
        rip_layer = build_stylus_ripples(self.ew, self.eh, self.px0, self.py0, play_t, play_t > 0.0)
        if rip_layer is not None:
            ell = ImageChops.add(ell, rip_layer)
        frame.paste(ell, (self.px0, self.py0), self.disc_mask)

        self._draw_stylus_fx(frame, ripple_t, glow_k)

        half = ARM_PATCH_SIZE // 2
        if abs(swing_deg) < 0.001 and lift < 0.001:
            paste_rgba_clipped(frame, self.arm_shadow, PIVOT_X - half, PIVOT_Y - half + 4.0)
            paste_rgba_clipped(frame, self.arm_base, PIVOT_X - half, PIVOT_Y - half)
        else:
            arm_rot = self.arm_base.rotate(swing_deg, resample=RESAMPLE_BICUBIC, expand=False)
            sh_rot = self.arm_shadow.rotate(swing_deg, resample=RESAMPLE_BILINEAR, expand=False)
            paste_rgba_clipped(frame, sh_rot, PIVOT_X - half - lift * 4.5, PIVOT_Y - half + 3.5 + lift * 8.0)
            paste_rgba_clipped(frame, arm_rot, PIVOT_X - half, PIVOT_Y - half - lift * 5.5)

        wave_k = ease_out_cubic(play_t / 1.30) if play_t > 0.0 else 0.0
        draw_sound_wave_3d(frame, play_t, wave_k)
        draw_coffee_steam(frame, total_t)

        self._draw_vu_meter(frame, vu_level, is_active)
        self._draw_analog_dial(frame, elapsed_sec)
        self._draw_timers_and_progress(frame, elapsed_sec, lap_sec)

        if fade_k < 0.999:
            frame = Image.blend(self.black_frame, frame, fade_k)
        return frame

    def tick(self):
        t_start = time.perf_counter()
        dt = min(0.05, max(0.001, t_start - self.last_time))
        self.last_time = t_start

        if self.state == "arm_in":
            self.total_t += dt
            if self.total_t >= T_DROP_END:
                excess = self.total_t - T_DROP_END
                self.total_t = T_DROP_END
                self.state = "playing"
                self.play_t = excess
                self.ripple_t = excess
                self.set_status("● playing  [V] Save 21s MP4  [S] Cover  [C] Replay")
        elif self.state == "playing":
            self.total_t += dt
            self.play_t += dt
            if self.ripple_t >= 0.0:
                self.ripple_t += dt
                if self.ripple_t > 0.72:
                    self.ripple_t = -1.0
            step = self.speed * smooth(0.0, 0.70, self.play_t) * dt
            self.angle = (self.angle + self.direction * step) % 360.0
            self.elapsed = (self.elapsed + dt) % TRACK_LENGTH_SEC
            self.angle_accum += step
            if self.angle_accum >= 360.0:
                self.angle_accum %= 360.0
                self.lap_sec = 0.0
            else:
                self.lap_sec += dt
            self.vu_level = VU_PEAK_TARGET * ease_out_cubic(self.play_t / VU_SWEEP_DUR)

        fade_k = ease_out_cubic(self.total_t / T_FADE_END)
        swing_deg, lift = self.compute_arm_pose(self.state, self.total_t)
        is_active = (self.state == "playing")
        glow_k = smooth(0.0, 0.25, self.play_t) if is_active else 0.0

        frame = self.render_frame(
            self.total_t, self.play_t, self.angle, swing_deg, lift,
            self.elapsed, self.lap_sec, self.vu_level, is_active,
            self.ripple_t, glow_k, fade_k,
        )
        disp = frame if (self.disp_w == W and self.disp_h == H) else frame.resize((self.disp_w, self.disp_h), RESAMPLE_BILINEAR)
        self.photo = ImageTk.PhotoImage(disp)
        self.canvas.itemconfig(self.img_item, image=self.photo)

        elapsed_ms = (time.perf_counter() - t_start) * 1000.0
        self.root.after(max(1, int(FRAME_MS - elapsed_ms)), self.tick)

    def _iter_export_frames(self, total_sec, fps, upscale=False, loop_fade_out=True):
        n = int(round(total_sec * fps))
        dt = 1.0 / fps
        sim_angle = sim_elapsed = sim_lap = sim_acc = 0.0
        for i in range(n):
            t = i * dt
            fade_in = ease_out_cubic(t / T_FADE_END)
            fade_out = smooth(0.0, 0.85, total_sec - t) if (loop_fade_out and t > total_sec - 0.85) else 1.0
            fade_k = min(fade_in, fade_out)

            if t < T_DROP_END:
                sw, lf = self.compute_arm_pose("arm_in", t)
                pt, vu, active, rip, gk = 0.0, 0.0, False, -1.0, 0.0
            else:
                pt = t - T_DROP_END
                sw, lf = 0.0, 0.0
                step = self.speed * smooth(0.0, 0.70, pt) * dt
                sim_angle = (sim_angle + self.direction * step) % 360.0
                sim_elapsed = min(TRACK_LENGTH_SEC, sim_elapsed + dt)
                sim_acc += step
                if sim_acc >= 360.0:
                    sim_acc %= 360.0
                    sim_lap = 0.0
                else:
                    sim_lap += dt
                vu = VU_PEAK_TARGET * ease_out_cubic(pt / VU_SWEEP_DUR)
                active, rip, gk = True, (pt if pt <= 0.70 else -1.0), smooth(0.0, 0.25, pt)
            fr = self.render_frame(t, pt, sim_angle, sw, lf, sim_elapsed, sim_lap, vu, active, rip, gk, fade_k)
            if upscale:
                fr = fr.resize((EXPORT_W, EXPORT_H), RESAMPLE_LANCZOS)
            yield i + 1, n, fr

    def save_reel_mp4(self, _=None):
        out_mp4 = os.path.join(SCRIPT_DIR, "vinyl_blue_ascii_21s_1080x1920.mp4")
        try:
            import imageio.v2 as imageio
            import numpy as np
        except ImportError:
            self.set_status('Run: pip install "imageio[ffmpeg]" (saving GIF...)')
            print('\n[!] Run once to enable 21-second MP4 export:  pip install "imageio[ffmpeg]"')
            self.root.update()
            self.save_gif()
            return

        total_frames = int(round(EXPORT_SECONDS * FPS))
        self.set_status(f"Exporting 21s MP4 (0/{total_frames} frames)...")
        self.root.update()
        try:
            writer = imageio.get_writer(
                out_mp4,
                fps=FPS,
                codec="libx264",
                pixelformat="yuv420p",
                quality=8,
                macro_block_size=8,
                ffmpeg_params=["-movflags", "+faststart"],
            )
            for idx, total, fr in self._iter_export_frames(EXPORT_SECONDS, FPS, upscale=True, loop_fade_out=True):
                writer.append_data(np.asarray(fr))
                if idx % 20 == 0 or idx == total:
                    self.set_status(f"Exporting 21s MP4: {idx}/{total} frames...")
                    self.root.update()
            writer.close()
            self.set_status("Saved: vinyl_blue_ascii_21s_1080x1920.mp4")
            print(f"Saved Instagram Reels MP4: {out_mp4} ({EXPORT_W}x{EXPORT_H}, {EXPORT_SECONDS}s @ {FPS}fps)")
        except Exception as exc:
            self.set_status("MP4 failed — check terminal")
            print(f'[!] MP4 export error: {exc}\nFix: pip install "imageio[ffmpeg]"')

    def save_png(self, _=None):
        out = os.path.join(SCRIPT_DIR, "vinyl_blue_ascii_cover_1080x1920.png")
        swing_deg, lift = self.compute_arm_pose(self.state, self.total_t)
        is_active = (self.state == "playing")
        fr = self.render_frame(
            self.total_t, self.play_t, self.angle, swing_deg, lift,
            self.elapsed, self.lap_sec, self.vu_level, is_active,
            self.ripple_t, 1.0 if is_active else 0.0, 1.0,
        ).resize((EXPORT_W, EXPORT_H), RESAMPLE_LANCZOS)
        fr.save(out)
        self.set_status("Saved 1080x1920 Cover PNG!")
        print(f"Saved: {out}")

    def save_gif(self, _=None):
        self.set_status("Saving 540x960 quick GIF (116 frames)...")
        self.root.update()
        frames = [fr for _, _, fr in self._iter_export_frames(5.8, 20, upscale=False, loop_fade_out=True)]
        out = os.path.join(SCRIPT_DIR, "vinyl_blue_ascii_540x960.gif")
        frames[0].save(out, save_all=True, append_images=frames[1:], duration=50, loop=0)
        self.set_status("Saved: vinyl_blue_ascii_540x960.gif")
        print(f"Saved: {out}")

    def toggle_play(self, _=None):
        if self.state == "arm_in":
            return
        if self.state == "playing":
            self.state = "paused"
            self.set_status("❚❚ paused   [Space] Play  [V] 21s MP4  [S] Cover")
        else:
            self.state = "playing"
            self.last_time = time.perf_counter()
            self.set_status("● playing  [V] Save 21s MP4  [S] Cover  [C] Replay")

    def reverse_dir(self, _=None):
        self.direction *= -1.0

    def faster(self, _=None):
        self.speed = min(180.0, self.speed + 10.0)

    def slower(self, _=None):
        self.speed = max(8.0, self.speed - 10.0)


def main():
    root = tk.Tk()
    TurntableApp(root)
    root.mainloop()


if __name__ == "__main__":
    main()
