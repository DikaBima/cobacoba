#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
MAKE A WISH - AN INTERACTIVE BIRTHDAY EXPERIENCE
A magical birthday celebration using Python, Pygame and NumPy.

    pip install pygame numpy
    python make_a_wish.py

CONTROLS
    SPACE  - hold to make your wish (builds wind), release to blow out the candles
    ENTER  - start the celebration (also skips ahead during the intro scenes)
    R      - restart the birthday experience
    F      - toggle fullscreen
    V      - toggle cinematic side background on / off
    ESC    - exit

No external image / video / audio assets are used: everything is drawn procedurally.
"""

import math
import random
import sys

import numpy as np
import pygame

# --------------------------------------------------------------------------------------
# Constants & palette
# --------------------------------------------------------------------------------------
W, H = 800, 1200
FPS = 60

IVORY = (246, 237, 217)
CHAMPAGNE = (236, 208, 140)
GOLD = (214, 178, 96)

CW, CH = 560, 520            # cake surface size
CAKE_X0 = 120                # screen x of cake surface (centres cake on x = 400)
CAKE_Y = 330                 # final screen y of cake surface
N_CANDLES = 9

SPARK_COLORS = {
    "gold": (255, 208, 110),
    "white": (255, 244, 225),
    "rose": (255, 170, 150),
    "blue": (170, 205, 255),
    "amber": (255, 150, 60),
    "champ": (245, 222, 160),
}
COL_NAMES = list(SPARK_COLORS.keys())


# --------------------------------------------------------------------------------------
# Small helpers
# --------------------------------------------------------------------------------------
def clamp(v, a=0.0, b=1.0):
    return a if v < a else b if v > b else v


def lerp(a, b, t):
    return a + (b - a) * t


def smooth(t):
    t = clamp(t)
    return t * t * (3 - 2 * t)


def ease_out_cubic(t):
    t = clamp(t)
    return 1 - (1 - t) ** 3


def ease_out_back(t, s=1.6):
    t = clamp(t) - 1.0
    return 1 + t * t * ((s + 1) * t + s)


def approach(cur, target, rate, dt):
    return cur + (target - cur) * (1.0 - math.exp(-rate * dt))


def scale_col(c, k):
    return (int(clamp(c[0] * k, 0, 255)), int(clamp(c[1] * k, 0, 255)), int(clamp(c[2] * k, 0, 255)))


def shade(nx):
    """Cylinder shading across x in [-1, 1] (light from the upper left)."""
    s = 0.60 + 0.40 * math.sqrt(max(0.0, 1 - nx * nx)) - 0.12 * nx
    s += 0.16 * math.exp(-((nx + 0.5) / 0.13) ** 2)
    return clamp(s, 0.25, 1.25)


def cat_attrs(obj, new):
    for k, v in new.items():
        setattr(obj, k, np.concatenate([getattr(obj, k), v]))


def filt_attrs(obj, names, mask):
    for k in names:
        setattr(obj, k, getattr(obj, k)[mask])


# --------------------------------------------------------------------------------------
# Procedural sprites
# --------------------------------------------------------------------------------------
def make_radial(w, h, cx, cy, rx, ry, color, power=2.0, normalize=False):
    xs = (np.arange(w) + 0.5 - cx) / rx
    ys = (np.arange(h) + 0.5 - cy) / ry
    d = np.sqrt(xs[:, None] ** 2 + ys[None, :] ** 2)
    f = np.clip(1.0 - d, 0.0, 1.0) ** power
    if normalize and f.max() > 0:
        f = f / f.max()
    arr = (f[:, :, None] * np.array(color, dtype=np.float32)[None, None, :]).astype(np.uint8)
    return pygame.surfarray.make_surface(arr).convert()


def glow_surf(rx, ry, color, power=2.0):
    return make_radial(int(rx * 2), int(ry * 2), rx, ry, rx, ry, color, power)


class Glow:
    """Additive light sprite with optional cached intensity levels."""

    def __init__(self, surf, cache=True):
        self.base = surf
        self.w, self.h = surf.get_size()
        self.cache = {} if cache else None

    def _get(self, k):
        lvl = int(clamp(k) * 24 + 0.5)
        if lvl <= 0:
            return None
        if self.cache is not None and lvl in self.cache:
            return self.cache[lvl]
        s = self.base.copy()
        v = int(255 * lvl / 24)
        s.fill((v, v, v), special_flags=pygame.BLEND_RGB_MULT)
        if self.cache is not None:
            self.cache[lvl] = s
        return s

    def add(self, dest, x, y, k):
        if k < 0.02:
            return
        s = self._get(k)
        if s is not None:
            dest.blit(s, (int(x - self.w / 2), int(y - self.h / 2)), special_flags=pygame.BLEND_RGB_ADD)


class SparkBank:
    """Tiny additive glow dots in several colours / sizes / brightness levels."""

    def __init__(self):
        self.c = {}

    def get(self, name, r, lvl):
        key = (name, r, lvl)
        s = self.c.get(key)
        if s is None:
            col = [int(v * lvl / 15.0) for v in SPARK_COLORS[name]]
            s = make_radial(2 * r, 2 * r, r, r, r, r, col, 2.0, normalize=True)
            self.c[key] = s
        return s


def make_puff(size):
    s = pygame.Surface((size, size), pygame.SRCALPHA)
    xs = (np.arange(size) + 0.5 - size / 2) / (size / 2)
    d = np.sqrt(xs[:, None] ** 2 + xs[None, :] ** 2)
    a = (np.clip(1 - d, 0, 1) ** 1.4 * 255).astype(np.uint8)
    rgb = pygame.surfarray.pixels3d(s)
    rgb[:, :, 0] = 214
    rgb[:, :, 1] = 214
    rgb[:, :, 2] = 228
    del rgb
    al = pygame.surfarray.pixels_alpha(s)
    al[:, :] = a
    del al
    return s


def make_beam(w=520, h=720):
    ys = np.arange(h) / float(h)
    hw = 40 + 210 * ys
    xs = np.arange(w) - w / 2 + 0.5
    prof = np.exp(-((xs[:, None] / hw[None, :]) ** 2) * 2.6)
    along = (0.25 + 0.75 * ys ** 0.8) * np.clip(1 - ys ** 5, 0, 1)
    f = prof * along[None, :]
    arr = (f[:, :, None] * np.array((255, 226, 160), dtype=np.float32)[None, None, :] * 0.55).astype(np.uint8)
    return pygame.surfarray.make_surface(arr).convert()


def build_background():
    t = np.linspace(0, 1, H)
    top = np.array([5, 8, 26], dtype=np.float32)
    mid = np.array([13, 21, 60], dtype=np.float32)
    bot = np.array([3, 5, 15], dtype=np.float32)
    k1 = np.clip(t / 0.55, 0, 1)[:, None]
    k2 = np.clip((t - 0.55) / 0.45, 0, 1)[:, None]
    col = np.where((t < 0.55)[:, None], top * (1 - k1) + mid * k1, mid * (1 - k2) + bot * k2)
    arr = np.repeat(col[None, :, :], W, axis=0).astype(np.float32)
    xs = (np.arange(W) - 400) / 430.0
    ys = (np.arange(H) - 590) / 600.0
    d = np.sqrt(xs[:, None] ** 2 + ys[None, :] ** 2)
    arr += (np.clip(1 - d, 0, 1) ** 1.8)[:, :, None] * np.array([14, 26, 66], dtype=np.float32)
    rng = np.random.default_rng(3)
    for _ in range(180):
        x = int(rng.integers(1, W - 1))
        y = int(rng.integers(1, int(H * 0.62)))
        b = float(rng.uniform(25, 95))
        arr[x, y, :] += np.array([b * 0.9, b * 0.95, b], dtype=np.float32)
        if rng.random() < 0.18:
            for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                arr[x + dx, y + dy, :] += b * 0.3
    return pygame.surfarray.make_surface(np.clip(arr, 0, 255).astype(np.uint8)).convert()


def build_vignette():
    w, h = W // 2, H // 2
    xs = (np.arange(w) + 0.5 - w / 2) / (w / 2)
    ys = (np.arange(h) + 0.5 - h / 2) / (h / 2)
    r = np.sqrt(xs[:, None] ** 2 * 0.85 + ys[None, :] ** 2 * 0.85)
    v = 1 - 0.62 * np.clip(r / 1.15, 0, 1) ** 2.2
    arr = np.repeat((v * 255)[:, :, None], 3, axis=2).astype(np.uint8)
    return pygame.surfarray.make_surface(arr).convert()


# --------------------------------------------------------------------------------------
# The cake (drawn once at 2x and smooth-scaled for anti-aliasing)
# --------------------------------------------------------------------------------------
def build_cake(candle_pos):
    K = 2
    S = pygame.Surface((CW * K, CH * K), pygame.SRCALPHA)
    rnd = random.Random(21)
    cx = 280

    def P(v):
        return int(round(v * K))

    def ell(x, y, rx, ry, col, width=0):
        r = pygame.Rect(0, 0, max(2, P(rx * 2)), max(2, P(ry * 2)))
        r.center = (P(x), P(y))
        pygame.draw.ellipse(S, col, r, P(width) if width else 0)

    def slices(x, rx, ya, yb, ry, color, k=1.0):
        for X in range(P(x - rx), P(x + rx)):
            nx = (X + 0.5 - x * K) / (rx * K)
            if abs(nx) >= 1.0:
                continue
            e = math.sqrt(1 - nx * nx) * ry
            pygame.draw.line(S, scale_col(color, shade(nx) * k), (X, P(ya + e)), (X, P(yb + e)))

    def pearl(x, y, r, k=1.0):
        ell(x, y + 0.5, r, r, scale_col((140, 108, 52), k))
        ell(x, y, r * 0.92, r * 0.92, scale_col((238, 212, 152), k))
        ell(x - r * 0.28, y - r * 0.3, r * 0.34, r * 0.28, (255, 251, 238))

    def rosette(x, y, r, k):
        ell(x, y + 0.7, r, r * 0.85, scale_col((190, 172, 140), k))
        ell(x, y, r * 0.96, r * 0.86, scale_col((253, 249, 238), k))
        rect = pygame.Rect(P(x - r * 0.6), P(y - r * 0.5), P(r * 1.2), P(r * 1.0))
        pygame.draw.arc(S, scale_col((205, 188, 156), k), rect, 0.4, 4.4, P(0.9))
        ell(x - r * 0.25, y - r * 0.3, r * 0.26, r * 0.2, (255, 255, 252))

    def drips(x, rx, yt, ry, lo, hi, color):
        xx = x - rx + 14
        while xx < x + rx - 12:
            nx = (xx - x) / rx
            e = math.sqrt(max(0.0, 1 - nx * nx)) * ry
            L = rnd.uniform(lo, hi)
            wd = rnd.uniform(10, 15)
            col = scale_col(color, shade(nx) * 0.98)
            ye = yt + e
            pygame.draw.rect(S, col, (P(xx - wd / 2), P(ye - 2), P(wd), P(L + 2)))
            pygame.draw.circle(S, col, (P(xx), P(ye + L)), P(wd / 2))
            pygame.draw.line(S, scale_col((255, 255, 250), shade(nx)),
                             (P(xx - wd * 0.18), P(ye + 2)), (P(xx - wd * 0.18), P(ye + L - 1)), P(1.2))
            xx += rnd.uniform(17, 26)

    def flakes(x, rx, ya, yb, ry, n, gold):
        for _ in range(n):
            nx = rnd.uniform(-0.88, 0.88)
            e = math.sqrt(1 - nx * nx) * ry
            px = x + rx * nx
            py = rnd.uniform(ya, yb) + e
            r = rnd.uniform(1.6, 3.4)
            pts = [(P(px + math.cos(a) * r * rnd.uniform(0.5, 1.2)), P(py + math.sin(a) * r * rnd.uniform(0.5, 1.2)))
                   for a in np.linspace(0, 2 * math.pi, 6, endpoint=False)]
            pygame.draw.polygon(S, scale_col(gold, shade(nx) * rnd.uniform(0.85, 1.1)), pts)

    CREAM = (238, 226, 200)
    FROST = (253, 249, 238)
    NAVY = (16, 26, 70)
    GL = (214, 178, 96)
    GLH = (248, 226, 158)

    # --- plate / stand --------------------------------------------------------------
    ell(cx, 466, 270, 45, (84, 62, 26))
    ell(cx, 456, 270, 45, (228, 196, 128))
    ell(cx, 456, 254, 40, (206, 172, 98))
    ell(cx, 454, 238, 36, (240, 220, 172))
    ell(cx, 456, 270, 45, (255, 236, 178), width=1.5)
    shd = pygame.Surface(S.get_size(), pygame.SRCALPHA)
    xs = (np.arange(S.get_width()) + 0.5 - P(cx)) / P(214)
    ys = (np.arange(S.get_height()) + 0.5 - P(454)) / P(46)
    dd = np.sqrt(xs[:, None] ** 2 + ys[None, :] ** 2)
    al = pygame.surfarray.pixels_alpha(shd)
    al[:, :] = (np.clip(1 - dd, 0, 1) ** 0.55 * 150).astype(np.uint8)
    del al
    S.blit(shd, (0, 0))

    # --- bottom tier ----------------------------------------------------------------
    bx, bry, byt, byb = 190, 38, 336, 446
    slices(cx, bx, byt, byb, bry, CREAM)
    # navy ribbon with gold trim
    slices(cx, bx, byb - 60, byb - 24, bry, NAVY)
    slices(cx, bx, byb - 52, byb - 50, bry, (44, 60, 128))
    slices(cx, bx, byb - 62, byb - 59, bry, GL)
    slices(cx, bx, byb - 25, byb - 22, bry, GL)
    slices(cx, bx, byb - 62, byb - 61, bry, GLH)
    for a in np.arange(-78, 79, 7.5):
        rad = math.radians(a)
        px = cx + bx * math.sin(rad)
        py = byb - 42 + math.cos(rad) * bry
        s = shade(math.sin(rad))
        pygame.draw.circle(S, scale_col(GLH, s), (P(px), P(py)), P(2.2))
        pygame.draw.circle(S, scale_col((255, 250, 225), s), (P(px - 0.5), P(py - 0.6)), P(0.8))
    flakes(cx, bx, byb - 20, byb - 9, bry, 12, GL)
    for a in np.arange(-86, 87, 4.8):
        rad = math.radians(a)
        pearl(cx + bx * math.sin(rad), byb + math.cos(rad) * bry - 3.5, 3.3, shade(math.sin(rad)))
    drips(cx, bx, byt, bry, 12, 36, FROST)
    ell(cx, byt, bx, bry, scale_col(FROST, 0.93))
    ell(cx, byt + 0.8, bx - 4, bry - 1.8, FROST)
    ell(cx - 14, byt - 1, bx * 0.78, bry * 0.55, (255, 253, 246))
    ell(cx, byt, bx, bry, (255, 255, 250), width=1)

    def rosette_ring(front):
        for a in np.arange(0, 360, 9):
            rad = math.radians(a)
            sx, sy = math.cos(rad), math.sin(rad)
            if (sy >= 0) != front:
                continue
            rosette(cx + 162 * sx, byt + 32 * sy, 6.2, shade(sx))

    rosette_ring(False)

    # --- top tier -------------------------------------------------------------------
    tx, try_, tyt, tyb = 125, 25, 241, 336
    CREAM2 = (242, 231, 208)
    slices(cx, tx, tyt, tyb, try_, CREAM2)
    flakes(cx, tx, tyt + 62, tyb - 12, try_, 16, GL)
    # pearl swags
    angs = np.linspace(-70, 70, 7)
    pts = []
    for a in angs:
        rad = math.radians(a)
        pts.append((cx + tx * math.sin(rad), tyt + 44 + math.cos(rad) * try_, math.sin(rad)))
    for (x1, y1, n1), (x2, y2, n2) in zip(pts, pts[1:]):
        for j in range(1, 6):
            u = j / 6.0
            pearl(lerp(x1, x2, u), lerp(y1, y2, u) + 13 * math.sin(math.pi * u), 2.1, shade(lerp(n1, n2, u)))
    for (x1, y1, n1) in pts:
        pearl(x1, y1, 3.2, shade(n1))
    for a in np.arange(-86, 87, 6.0):
        rad = math.radians(a)
        pearl(cx + tx * math.sin(rad), tyb + math.cos(rad) * try_ - 3.3, 3.0, shade(math.sin(rad)))
    drips(cx, tx, tyt, try_, 10, 30, FROST)
    ell(cx, tyt, tx, try_, scale_col(FROST, 0.93))
    ell(cx, tyt + 0.8, tx - 4, try_ - 1.6, FROST)
    ell(cx - 12, tyt - 1, tx * 0.74, try_ * 0.55, (255, 253, 246))
    ell(cx, tyt, tx, try_, (255, 255, 250), width=1)
    for a in np.arange(0, 360, 9):
        rad = math.radians(a)
        pearl(cx + 112 * math.cos(rad), tyt + 22 * math.sin(rad), 3.0, 0.95)
    # gold dust on the top face
    for _ in range(26):
        a = rnd.uniform(0, 2 * math.pi)
        r = math.sqrt(rnd.uniform(0, 1)) * 0.8
        pygame.draw.circle(S, (230, 196, 112), (P(cx + tx * r * math.cos(a)), P(tyt + try_ * r * math.sin(a))),
                           P(rnd.uniform(0.5, 1.1)))
    # candle contact shadows
    for (x, y) in candle_pos:
        sh = pygame.Surface((P(24), P(10)), pygame.SRCALPHA)
        pygame.draw.ellipse(sh, (120, 95, 50, 110), sh.get_rect())
        S.blit(sh, (P(x - 12), P(y - 5)))

    rosette_ring(True)
    return pygame.transform.smoothscale(S, (CW, CH))


def make_candle(kind):
    K = 3
    cw, ch = 9, 58
    SW, SH = 18, 72
    ox, by = 9, 65
    S = pygame.Surface((SW * K, SH * K), pygame.SRCALPHA)

    def P(v):
        return int(round(v * K))

    bodies = [(250, 243, 226), (234, 208, 144), (24, 34, 84)]
    stripes = [(214, 178, 96), (252, 244, 226), (214, 178, 96)]
    body, st = bodies[kind], stripes[kind]
    for X in range(P(ox - cw / 2), P(ox + cw / 2)):
        nx = (X + 0.5 - ox * K) / (cw / 2 * K)
        pygame.draw.line(S, scale_col(body, shade(nx)), (X, P(by - ch)), (X, P(by)))
    pygame.draw.ellipse(S, scale_col(body, 0.7), pygame.Rect(P(ox - cw / 2), P(by - 1.6), P(cw), P(3.2)))
    for yy in range(-6, ch, 9):
        y0 = by - ch + yy
        for X in range(P(ox - cw / 2), P(ox + cw / 2)):
            nx = (X + 0.5 - ox * K) / (cw / 2 * K)
            yl = y0 + (nx + 1) * 0.5 * 4.5
            if by - ch + 1 <= yl <= by - 1:
                pygame.draw.line(S, scale_col(st, shade(nx)), (X, P(yl)), (X, P(yl) + P(1.1)))
    pygame.draw.ellipse(S, scale_col(body, 1.08), pygame.Rect(P(ox - cw / 2), P(by - ch - 1.6), P(cw), P(3.2)))
    pygame.draw.ellipse(S, scale_col(body, 0.55), pygame.Rect(P(ox - 2.4), P(by - ch - 0.7), P(4.8), P(1.4)))
    pygame.draw.line(S, (36, 28, 26), (P(ox), P(by - ch)), (P(ox + 0.4), P(by - ch - 4.5)), P(1.2))
    return pygame.transform.smoothscale(S, (SW, SH))


# --------------------------------------------------------------------------------------
# Text
# --------------------------------------------------------------------------------------
def make_font(size, bold=False, italic=False):
    names = "georgia,palatinolinotype,palatino,garamond,bookantiqua,timesnewroman,dejavuserif,serif"
    return pygame.font.SysFont(names, size, bold=bold, italic=italic)


def render_spaced(font, text, color, spacing):
    if spacing == 0:
        return font.render(text, True, color).convert_alpha()
    glyphs = [font.render(ch, True, color) for ch in text]
    widths = [font.size(ch)[0] for ch in text]
    total = sum(widths) + spacing * (len(text) - 1)
    surf = pygame.Surface((max(1, total), font.get_height()), pygame.SRCALPHA)
    x = 0
    for g, w in zip(glyphs, widths):
        surf.blit(g, (x, 0))
        x += w + spacing
    return surf


def gold_gradient(surf):
    w, h = surf.get_size()
    t = np.linspace(0, 1, h)
    xs = [0.0, 0.5, 1.0]
    cs = [(255, 246, 214), (238, 203, 122), (176, 134, 56)]
    cols = np.zeros((h, 3))
    for c in range(3):
        cols[:, c] = np.interp(t, xs, [k[c] for k in cs])
    arr = np.repeat(cols[None, :, :], w, axis=0).astype(np.uint8)
    g = pygame.surfarray.make_surface(arr)
    out = surf.copy()
    out.blit(g, (0, 0), special_flags=pygame.BLEND_RGB_MULT)
    return out


class LetterLine:
    """A line of gold letters that can animate in one by one."""

    def __init__(self, text, font, spacing):
        self.letters = []
        x = 0
        for ch in text:
            w = font.size(ch)[0]
            if ch == " ":
                self.letters.append((None, x, w))
            else:
                s = gold_gradient(font.render(ch, True, (255, 255, 255)).convert_alpha())
                self.letters.append((s, x, w))
            x += w + spacing
        self.width = x - spacing

    def draw(self, scr, cx, cy, t, alpha=1.0, wave_t=None, stagger=0.07):
        x0 = cx - self.width / 2
        for i, (s, x, w) in enumerate(self.letters):
            if s is None:
                continue
            lt = (t - i * stagger) / 0.8
            if lt <= 0:
                continue
            e = ease_out_cubic(lt)
            a = clamp(lt * 1.8) * alpha
            if a <= 0.01:
                continue
            yo = (1 - e) * 60
            if wave_t is not None:
                yo += math.sin(wave_t * 2.0 + i * 0.55) * 3.0
            spr = s
            if lt < 1.0:
                sc = lerp(1.5, 1.0, ease_out_back(lt))
                spr = pygame.transform.smoothscale(s, (max(1, int(s.get_width() * sc)), max(1, int(s.get_height() * sc))))
            spr.set_alpha(int(255 * clamp(a)))
            scr.blit(spr, spr.get_rect(center=(int(x0 + x + w / 2), int(cy + yo))))


# --------------------------------------------------------------------------------------
# Particle systems (NumPy-vectorised updates)
# --------------------------------------------------------------------------------------
class Motes:
    """Ambient floating golden dust."""

    def __init__(self, n, rng):
        self.p = np.stack([rng.uniform(0, W, n), rng.uniform(0, H, n)], 1)
        self.v = np.stack([rng.uniform(-8, 8, n), rng.uniform(-24, -6, n)], 1)
        self.ph = rng.uniform(0, 6.283, n)
        self.tw = rng.uniform(0.8, 2.4, n)
        self.sz = rng.choice([2, 2, 3, 3, 4], n)

    def update(self, dt, t, wind):
        self.p[:, 0] += (self.v[:, 0] + np.sin(t * 0.6 + self.ph) * 10 + wind * 60) * dt
        self.p[:, 1] += self.v[:, 1] * dt
        self.p[:, 0] %= W
        self.p[:, 1] %= H

    def draw(self, scr, bank, t, k):
        lv = ((0.25 + 0.75 * (0.5 + 0.5 * np.sin(t * self.tw + self.ph))) * k * 13).astype(int)
        for (x, y), s, l in zip(self.p.tolist(), self.sz.tolist(), lv.tolist()):
            if l <= 0:
                continue
            spr = bank.get("gold", s, l)
            r = spr.get_width() // 2
            scr.blit(spr, (int(x) - r, int(y) - r), special_flags=pygame.BLEND_RGB_ADD)


class Sparks:
    """Generic additive spark system (reveal burst, fireworks, snuff sparks)."""

    NAMES = ["p", "v", "age", "life", "drag", "grav", "size", "col"]

    def __init__(self):
        self.p = np.zeros((0, 2))
        self.v = np.zeros((0, 2))
        self.age = np.zeros(0)
        self.life = np.zeros(0)
        self.drag = np.zeros(0)
        self.grav = np.zeros(0)
        self.size = np.zeros(0, dtype=int)
        self.col = np.zeros(0, dtype=int)

    def add(self, pos, vel, life, drag, grav, size, col):
        n = len(life)
        cat_attrs(self, dict(p=np.asarray(pos, dtype=float), v=np.asarray(vel, dtype=float), age=np.zeros(n),
                             life=np.asarray(life, dtype=float), drag=np.asarray(drag, dtype=float),
                             grav=np.asarray(grav, dtype=float), size=np.asarray(size, dtype=int),
                             col=np.asarray(col, dtype=int)))

    def update(self, dt):
        if len(self.age) == 0:
            return
        self.v *= np.exp(-self.drag * dt)[:, None]
        self.v[:, 1] += self.grav * dt
        self.p += self.v * dt
        self.age += dt
        keep = self.age < self.life
        if not keep.all():
            filt_attrs(self, self.NAMES, keep)

    def draw(self, surf, bank, scale=1.0):
        if len(self.age) == 0:
            return
        f = np.clip(1 - self.age / self.life, 0, 1)
        lv = (f ** 0.6 * 15).astype(int)
        for (x, y), s, c, l in zip(self.p.tolist(), self.size.tolist(), self.col.tolist(), lv.tolist()):
            if l <= 0:
                continue
            spr = bank.get(COL_NAMES[c], s, l)
            r = spr.get_width() // 2
            surf.blit(spr, (int(x * scale) - r, int(y * scale) - r), special_flags=pygame.BLEND_RGB_ADD)


class Gather:
    """Golden particles that spiral in towards the candles (wish energy)."""

    NAMES = ["p", "v", "tg", "age", "life", "sz"]

    def __init__(self):
        self.p = np.zeros((0, 2))
        self.v = np.zeros((0, 2))
        self.tg = np.zeros((0, 2))
        self.age = np.zeros(0)
        self.life = np.zeros(0)
        self.sz = np.zeros(0, dtype=int)

    def spawn(self, n, center, rmin, rmax, targets, rng):
        if n <= 0 or len(targets) == 0:
            return
        ang = rng.uniform(0, 2 * np.pi, n)
        r = rng.uniform(rmin, rmax, n)
        pos = np.stack([center[0] + np.cos(ang) * r, center[1] + np.sin(ang) * r * 0.75], 1)
        tg = targets[rng.integers(0, len(targets), n)]
        vel = np.stack([-np.sin(ang), np.cos(ang)], 1) * rng.uniform(40, 120, n)[:, None]
        cat_attrs(self, dict(p=pos, v=vel, tg=tg, age=np.zeros(n), life=rng.uniform(1.6, 2.6, n),
                             sz=rng.choice([2, 3, 3, 4], n)))

    def update(self, dt):
        if len(self.age) == 0:
            return
        d = self.tg - self.p
        self.v += d * 3.2 * dt
        self.v *= math.exp(-1.7 * dt)
        self.p += self.v * dt
        self.age += dt
        dist = np.sqrt((d ** 2).sum(1))
        keep = (self.age < self.life) & (dist > 5)
        if not keep.all():
            filt_attrs(self, self.NAMES, keep)

    def draw(self, scr, bank):
        if len(self.age) == 0:
            return
        fade = np.clip(self.age / 0.3, 0, 1) * np.clip((self.life - self.age) / 0.5, 0, 1)
        lv = (fade * 15).astype(int)
        for (x, y), s, l in zip(self.p.tolist(), self.sz.tolist(), lv.tolist()):
            if l <= 0:
                continue
            spr = bank.get("gold", s, l)
            r = spr.get_width() // 2
            scr.blit(spr, (int(x) - r, int(y) - r), special_flags=pygame.BLEND_RGB_ADD)


class WindFX:
    """Faint streaks flowing from the viewer towards the candles."""

    NAMES = ["p", "v", "tg", "age"]

    def __init__(self):
        self.p = np.zeros((0, 2))
        self.v = np.zeros((0, 2))
        self.tg = np.zeros((0, 2))
        self.age = np.zeros(0)

    def update(self, dt, wind, rng):
        if wind > 0.04:
            n = int(rng.poisson(wind * 95 * dt))
            if n > 0:
                x = 400 + rng.normal(0, 150, n)
                y = rng.uniform(1000, 1170, n)
                tx = 400 + rng.uniform(-80, 80, n)
                ty = rng.uniform(535, 585, n)
                d = np.stack([tx - x, ty - y], 1)
                d /= np.linalg.norm(d, axis=1)[:, None]
                v = d * rng.uniform(520, 820, n)[:, None]
                cat_attrs(self, dict(p=np.stack([x, y], 1), v=v, tg=np.stack([tx, ty], 1), age=np.zeros(n)))
        if len(self.age) == 0:
            return
        self.p += self.v * dt
        self.age += dt
        d = self.tg - self.p
        dist = np.sqrt((d ** 2).sum(1))
        near = dist < 170
        self.v[near, 0] += (1 - dist[near] / 170) * 1300 * dt
        self.v[near, 1] *= (1 - 2.0 * dt)
        keep = (dist > 24) & (self.age < 2.2)
        if not keep.all():
            filt_attrs(self, self.NAMES, keep)

    def draw(self, scr, bank, wind):
        if len(self.age) == 0 or wind < 0.03:
            return
        for (x, y), (vx, vy), (tx, ty), age in zip(self.p.tolist(), self.v.tolist(), self.tg.tolist(), self.age.tolist()):
            dist = math.hypot(tx - x, ty - y)
            a = wind * clamp(age / 0.2) * (0.35 + 0.65 * clamp(dist / 450))
            l = int(a * 12)
            if l <= 0:
                continue
            for k in range(4):
                q = k * 0.011
                spr = bank.get("blue", 2 if k < 2 else 1, max(1, l - k * 2))
                r = spr.get_width() // 2
                scr.blit(spr, (int(x - vx * q) - r, int(y - vy * q) - r), special_flags=pygame.BLEND_RGB_ADD)


class Smoke:
    """Curling smoke rising from extinguished wicks."""

    SIZES = [4, 6, 8, 11, 15, 20, 27, 36, 48, 64]
    NAMES = ["p", "age", "life", "s0", "ph", "a0"]

    def __init__(self):
        self.sprites = [make_puff(s) for s in self.SIZES]
        self.sz_arr = np.array(self.SIZES, dtype=np.float32)
        self.clear()

    def clear(self):
        self.p = np.zeros((0, 2))
        self.age = np.zeros(0)
        self.life = np.zeros(0)
        self.s0 = np.zeros(0)
        self.ph = np.zeros(0)
        self.a0 = np.zeros(0)

    def emit(self, x, y, n, rng, a0, s0, life=(3.0, 4.6)):
        if n <= 0:
            return
        cat_attrs(self, dict(p=np.stack([x + rng.normal(0, 0.8, n), y + rng.normal(0, 0.8, n)], 1),
                             age=np.zeros(n), life=rng.uniform(life[0], life[1], n),
                             s0=np.full(n, float(s0)) * rng.uniform(0.8, 1.2, n),
                             ph=rng.uniform(0, 6.283, n), a0=np.full(n, float(a0))))

    def update(self, dt, wind):
        if len(self.age) == 0:
            return
        an = self.age / self.life
        curl = (np.sin(self.age * 2.2 + self.ph + self.p[:, 1] * 0.017) * (5 + 36 * an)
                + np.sin(self.age * 4.3 + self.ph * 1.7) * (2 + 9 * an))
        vx = curl + wind * 170 * (0.4 + an)
        vy = -(58 - 30 * an)
        self.p[:, 0] += vx * dt
        self.p[:, 1] += vy * dt
        self.age += dt
        keep = self.age < self.life
        if not keep.all():
            filt_attrs(self, self.NAMES, keep)

    def draw(self, scr):
        if len(self.age) == 0:
            return
        an = self.age / self.life
        size = self.s0 * (1 + 5.0 * an)
        idx = np.clip(np.searchsorted(self.sz_arr, size), 0, len(self.SIZES) - 1)
        alpha = self.a0 * (1 - an) ** 1.5 * np.clip(self.age / 0.3, 0, 1)
        for (x, y), i, a in zip(self.p.tolist(), idx.tolist(), alpha.tolist()):
            a8 = int(a * 255)
            if a8 <= 1:
                continue
            spr = self.sprites[i]
            spr.set_alpha(a8)
            scr.blit(spr, (int(x - spr.get_width() / 2), int(y - spr.get_height() / 2)))


class Confetti:
    PAL = np.array([(238, 206, 128), (214, 176, 96), (252, 240, 214), (190, 150, 70),
                    (246, 222, 170), (255, 255, 250), (205, 160, 110), (226, 190, 150)], dtype=np.float32)
    NAMES = ["p", "vy", "ph", "ang", "spin", "flip", "fsp", "w", "h", "col"]

    def __init__(self):
        self.clear()

    def clear(self):
        self.p = np.zeros((0, 2))
        for k in self.NAMES[1:-1]:
            setattr(self, k, np.zeros(0))
        self.col = np.zeros((0, 3))

    def spawn(self, n, ylo, yhi, rng):
        if n <= 0:
            return
        cat_attrs(self, dict(
            p=np.stack([rng.uniform(-20, W + 20, n), rng.uniform(ylo, yhi, n)], 1),
            vy=rng.uniform(70, 170, n), ph=rng.uniform(0, 6.283, n), ang=rng.uniform(0, 6.283, n),
            spin=rng.uniform(-4, 4, n), flip=rng.uniform(0, 6.283, n), fsp=rng.uniform(3, 9, n),
            w=rng.uniform(5, 10, n), h=rng.uniform(9, 17, n),
            col=self.PAL[rng.integers(0, len(self.PAL), n)]))

    def update(self, dt, t, wind=0.0):
        if len(self.vy) == 0:
            return
        self.p[:, 1] += self.vy * dt
        self.p[:, 0] += (np.sin(t * 1.6 + self.ph) * 32 + wind * 40) * dt
        self.ang += self.spin * dt
        self.flip += self.fsp * dt
        keep = self.p[:, 1] < H + 30
        if not keep.all():
            filt_attrs(self, self.NAMES, keep)

    def draw(self, scr):
        n = len(self.vy)
        if n == 0:
            return
        fw = np.abs(np.cos(self.flip))
        hw = self.w * 0.5 * fw
        hh = self.h * 0.5
        lx = np.stack([-hw, hw, hw, -hw], 1)
        ly = np.stack([-hh, -hh, hh, hh], 1)
        cs, sn = np.cos(self.ang)[:, None], np.sin(self.ang)[:, None]
        X = self.p[:, 0:1] + lx * cs - ly * sn
        Y = self.p[:, 1:2] + lx * sn + ly * cs
        pts = np.stack([X, Y], 2).tolist()
        cols = (self.col * (0.55 + 0.45 * fw)[:, None]).astype(int).tolist()
        ys = self.p[:, 1].tolist()
        for i in range(n):
            if ys[i] < -20:
                continue
            pygame.draw.polygon(scr, cols[i], pts[i])


class Fireworks:
    """Rockets and bursts rendered into a half-res, fading trail layer behind the cake."""

    def __init__(self):
        self.layer = pygame.Surface((W // 2, 320), 0, 32)
        self.full = pygame.Surface((W, 640), 0, 32)
        self.reset()

    def reset(self):
        self.sparks = Sparks()
        self.rockets = []
        self.flashes = []
        self.timer = 0.3
        self.cool = 0.0
        self.dt = 1 / 60.0
        self.layer.fill((0, 0, 0))

    def launch(self, rng):
        self.rockets.append({
            "x": float(rng.uniform(120, 680)), "y": 800.0, "vy": -float(rng.uniform(560, 680)),
            "ty": float(rng.uniform(140, 420)),
            "kind": str(rng.choice(["peony", "ring", "willow", "peony"])),
            "col": str(rng.choice(["gold", "champ", "white", "rose", "blue", "gold"]))})

    def explode(self, x, y, r, rng):
        kind, col = r["kind"], r["col"]
        if kind == "peony":
            n = 110
            ang = rng.uniform(0, 2 * np.pi, n)
            sp = 300 * np.sqrt(rng.uniform(0.05, 1, n))
            drag, grav, life = 1.5, 75.0, rng.uniform(1.4, 2.1, n)
            vel = np.stack([np.cos(ang) * sp, np.sin(ang) * sp], 1)
        elif kind == "ring":
            n = 84
            ang = np.linspace(0, 2 * np.pi, n, endpoint=False)
            sq = rng.uniform(0.35, 1.0)
            rot = rng.uniform(0, np.pi)
            vx, vy = np.cos(ang) * 250, np.sin(ang) * 250 * sq
            vel = np.stack([vx * np.cos(rot) - vy * np.sin(rot), vx * np.sin(rot) + vy * np.cos(rot)], 1)
            drag, grav, life = 1.4, 55.0, rng.uniform(1.6, 2.2, n)
        else:
            n = 100
            ang = rng.uniform(0, 2 * np.pi, n)
            sp = rng.uniform(90, 250, n)
            drag, grav, life = 2.0, 120.0, rng.uniform(2.2, 3.2, n)
            vel = np.stack([np.cos(ang) * sp, np.sin(ang) * sp], 1)
            col = "gold" if rng.random() < 0.6 else "champ"
        main = COL_NAMES.index(col)
        cols = np.where(rng.random(n) < 0.75, main, COL_NAMES.index("white"))
        self.sparks.add(np.tile([x, y], (n, 1)), vel, life, np.full(n, drag), np.full(n, grav),
                        rng.choice([1, 2], n), cols)
        self.flashes.append((x, y, col))

    def update(self, dt, active, rng):
        self.dt = dt
        if active:
            self.timer -= dt
            if self.timer <= 0:
                self.launch(rng)
                self.timer = float(rng.uniform(0.5, 1.2))
        for r in self.rockets[:]:
            r["y"] += r["vy"] * dt
            r["vy"] *= (1 - 0.9 * dt)
            if r["y"] <= r["ty"] or r["vy"] > -110:
                self.explode(r["x"], r["y"], r, rng)
                self.rockets.remove(r)
        self.sparks.update(dt)
        if active or self.rockets or len(self.sparks.age):
            self.cool = 1.4
        else:
            self.cool = max(0.0, self.cool - dt)

    def draw(self, scr, bank):
        if self.cool <= 0:
            return
        fv = int(255 * 0.9 ** (self.dt * 60))
        self.layer.fill((fv, fv, fv), special_flags=pygame.BLEND_RGB_MULT)
        self.layer.fill((6, 6, 6), special_flags=pygame.BLEND_RGB_SUB)
        for x, y, col in self.flashes:
            spr = bank.get(col, 16, 11)
            self.layer.blit(spr, (int(x / 2) - 16, int(y / 2) - 16), special_flags=pygame.BLEND_RGB_ADD)
        self.flashes = []
        for r in self.rockets:
            if r["y"] < 640:
                spr = bank.get("white", 2, 15)
                self.layer.blit(spr, (int(r["x"] / 2) - 2, int(r["y"] / 2) - 2), special_flags=pygame.BLEND_RGB_ADD)
        self.sparks.draw(self.layer, bank, 0.5)
        pygame.transform.smoothscale(self.layer, (W, 640), self.full)
        scr.blit(self.full, (0, 0), special_flags=pygame.BLEND_RGB_ADD)


# --------------------------------------------------------------------------------------
# Candle
# --------------------------------------------------------------------------------------
class Candle:
    def __init__(self, i, lx, ly, kind, thr, order, rnd):
        self.i, self.lx, self.ly, self.kind = i, lx, ly, kind
        self.thr = thr                  # blow strength needed to put this one out
        self.order = order              # reveal order
        self.reveal = 0.0
        self.state = "idle"             # idle -> burning -> snuffing -> out
        self.f = 0.0                    # flame intensity 0..1
        self.wait = 0.0
        self.out_t = 0.0
        self.smoke_acc = 0.0
        self.flick = 1.0
        self.ph = [rnd.uniform(0, 6.283) for _ in range(5)]
        self.sx = self.sy = self.fy = 0.0

    def flicker(self, t):
        p = self.ph
        return (0.5 * math.sin(t * 5.1 + p[0])
                + 0.3 * math.sin(t * 8.3 + p[1] + 1.3 * math.sin(t * 1.7 + p[4]))
                + 0.2 * math.sin(t * 13.7 + p[2]))


# --------------------------------------------------------------------------------------
# The game
# --------------------------------------------------------------------------------------
class Game:
    def __init__(self):
        pygame.init()
        # Render every scene on the original 800x1200 logical canvas, then fit it
        # proportionally into the actual window / fullscreen display.
        self._responsive_fullscreen = False
        self._responsive_show_backdrop = True
        self._responsive_backdrop_cache = {}
        self._responsive_windowed_size = _responsive_initial_window_size()
        self.display_surface = pygame.display.set_mode(
            self._responsive_windowed_size, pygame.RESIZABLE
        )
        self.screen = pygame.Surface((W, H)).convert()
        self._responsive_touch_space = False
        pygame.display.set_caption("Make a Wish")
        pygame.mouse.set_visible(False)
        self.clock = pygame.time.Clock()
        self.nr = np.random.default_rng()
        self.build_assets()
        self.reset("title")

    # ------------------------------------------------------------------ assets
    def build_assets(self):
        self.bg = build_background()
        self.vig = build_vignette()
        self.lm = pygame.Surface((W // 2, H // 2), 0, 32)
        self.lm_full = pygame.Surface((W, H), 0, 32)
        self.bank = SparkBank()
        self.gl_candle = Glow(glow_surf(120, 120, (255, 196, 128), 2.0))
        self.gl_spot = Glow(glow_surf(190, 250, (255, 228, 172), 1.5), cache=False)
        self.gl_flame = Glow(glow_surf(50, 50, (255, 176, 80), 2.2))
        self.gl_halo = Glow(glow_surf(130, 130, (255, 150, 60), 2.6))
        self.gl_aura = Glow(glow_surf(320, 260, (255, 205, 120), 2.0), cache=False)
        self.gl_ember = Glow(glow_surf(18, 18, (255, 120, 50), 2.0))
        self.gl_text = Glow(glow_surf(300, 70, (255, 205, 120), 2.0), cache=False)
        self.gold_glow = Glow(make_radial(W, H, 400, 570, 540, 720, (255, 190, 100), 1.6), cache=False)
        self.beam = Glow(make_beam(), cache=False)
        self.flame_big = pygame.Surface((192, 224), pygame.SRCALPHA)
        self.flame_small = pygame.Surface((96, 112), pygame.SRCALPHA)

        self.candle_pos = []
        for k in range(N_CANDLES):
            a = math.pi / 2 + 2 * math.pi * k / N_CANDLES
            self.candle_pos.append((280 + 86 * math.cos(a), 241 + 17 * math.sin(a)))
        self.cake = build_cake(self.candle_pos)
        self.candle_sprites = [make_candle(k) for k in range(3)]

        rows = 150
        crop = self.cake.subsurface(pygame.Rect(0, 507 - rows, CW, rows)).copy()
        refl = pygame.transform.flip(crop, False, True)
        refl = pygame.transform.smoothscale(refl, (CW, int(rows * 0.75)))
        hh = refl.get_height()
        al = pygame.surfarray.pixels_alpha(refl)
        g = (np.clip(1 - np.arange(hh) / hh, 0, 1) ** 1.7) * 0.30
        al[:, :] = (al * g[None, :]).astype(np.uint8)
        del al
        self.refl = refl

        self.smoke = Smoke()
        self.fw = Fireworks()
        self.motes = Motes(90, self.nr)
        self.build_texts()

    def build_texts(self):
        ivory = (244, 234, 214)
        f_it34 = make_font(34, italic=True)
        f_it28 = make_font(28, italic=True)
        f_it24 = make_font(24, italic=True)
        f_small = make_font(17)
        f_title = make_font(66, bold=True)
        f_wish = make_font(66, bold=True)
        f_hb = make_font(86, bold=True)
        f_cd = make_font(170)
        tx = {}
        tx["t1"] = render_spaced(f_it34, "Someone special is celebrating today...", ivory, 0)
        tx["t2a"] = render_spaced(f_it34, "Before we celebrate...", ivory, 0)
        tx["t2b"] = render_spaced(f_it34, "Close your eyes and make a wish.", ivory, 0)
        for d in "321":
            tx["cd" + d] = gold_gradient(render_spaced(f_cd, d, (255, 255, 255), 0))
        tx["instr"] = render_spaced(f_it28, "Press and hold SPACE to make your wish.", ivory, 0)
        tx["keep"] = render_spaced(f_it28, "Keep holding...", ivory, 0)
        tx["release"] = render_spaced(f_it28, "Now - release.", (255, 226, 160), 0)
        tx["almost"] = render_spaced(f_it28, "So close - one more try. Hold a little longer.", ivory, 0)
        tx["short"] = render_spaced(f_it28, "Hold a little longer...", ivory, 0)
        tx["title"] = gold_gradient(render_spaced(f_title, "MAKE A WISH", (255, 255, 255), 12))
        tx["title_sub"] = render_spaced(f_it28, "an interactive birthday surprise", ivory, 0)
        tx["press_enter"] = render_spaced(f_it28, "Press ENTER to begin", (255, 226, 160), 0)
        tx["sub_wish"] = render_spaced(f_it34, "Now let the beautiful things begin.", ivory, 0)
        tx["sub_hb"] = render_spaced(f_it34, "May every little wish find its way to you.", ivory, 0)
        tx["replay"] = render_spaced(f_it24, "Press R to replay", (255, 226, 160), 0)
        tx["footer"] = render_spaced(f_small, "R  restart   M  sound test   F  fullscreen   ESC  exit", (200, 190, 170), 1)
        self.tx = tx
        self.ln_wish = LetterLine("WISH MADE.", f_wish, 8)
        self.ln_happy = LetterLine("HAPPY", f_hb, 7)
        self.ln_bday = LetterLine("BIRTHDAY!", f_hb, 7)

    # ------------------------------------------------------------------ state
    def reset(self, to="intro"):
        rnd = random.Random()
        thr = list(np.linspace(0.15, 0.82, N_CANDLES))
        rnd.shuffle(thr)
        order = list(range(N_CANDLES))
        rnd.shuffle(order)
        self.candles = [Candle(i, lx, ly, i % 3, float(thr[i]), order[i], rnd)
                        for i, (lx, ly) in enumerate(self.candle_pos)]
        self.t = 0.0
        self.ts = 0.0
        self.smoke.clear()
        self.gather = Gather()
        self.burst = Sparks()
        self.windfx = WindFX()
        self.conf = Confetti()
        self.fw.reset()
        self.amb = 1.0
        self.amb_t = 1.0
        self.amb_rate = 2.0
        self.warm = 0.0
        self.warm_t = 0.0
        self.gold = 0.0
        self.gold_t = 0.0
        self.gold_rate = 3.0
        self.spot = 0.0
        self.spot_t = 0.0
        self.flash = 0.0
        self.wind = 0.0
        self.aura = 0.0
        self.charge = 0.0
        self.gust = 0.0
        self.rel_t = 0.0
        self.pending = []
        self.chosen_count = 0
        self.blow_phase = "ready"
        self.msg = ""
        self.msg_t = 99.0
        self.cake_p = 0.0
        self.cake_y = CAKE_Y + 720
        self.revealed = False
        self.state = ""
        self.set_state(to)

    def prepare_candles(self):
        for c in self.candles:
            c.reveal = 1.0
            if c.state == "idle":
                c.state = "burning"
                c.f = max(c.f, 0.4)

    def set_state(self, name):
        self.state = name
        self.ts = 0.0
        if name == "title":
            self.cake_p = 0.0
            self.amb_t = 1.0
        elif name == "intro":
            self.cake_p = 0.0
            self.amb_t, self.amb_rate = 0.8, 2.0
        elif name == "wish":
            self.cake_p = 1.0
            self.prepare_candles()
            self.amb_t, self.amb_rate = 0.2, 1.4
        elif name == "blow":
            self.cake_p = 1.0
            self.prepare_candles()
            self.blow_phase = "ready"
            self.charge = 0.0
            self.msg, self.msg_t = "", 99.0
            self.amb_t, self.amb_rate = 0.2, 2.0
        elif name == "reveal":
            self.revealed = False
            self.amb_t, self.amb_rate = 0.05, 3.0
        elif name == "celebrate":
            self.amb_t, self.amb_rate = 0.92, 1.2
            self.warm_t = 1.0
            self.gold_t, self.gold_rate = 0.42, 0.8
            self.spot_t = 1.0
            self.conf.spawn(220, -760, -20, self.nr)

    def on_enter(self):
        s = self.state
        if s == "title":
            self.set_state("intro")
        elif s == "intro":
            self.set_state("wish")
        elif s == "wish":
            self.set_state("blow")
        elif s == "reveal" and self.ts > 2.0:
            self.set_state("celebrate")

    # ------------------------------------------------------------------ update
    def update(self, dt):
        self.t += dt
        self.ts += dt
        space = (pygame.key.get_pressed()[pygame.K_SPACE]
                 or getattr(self, "_responsive_touch_space", False))
        getattr(self, "upd_" + self.state)(dt, space)

        if self.state != "blow":
            self.wind = approach(self.wind, 0.0, 5.0, dt)
        self.amb = approach(self.amb, self.amb_t, self.amb_rate, dt)
        self.warm = approach(self.warm, self.warm_t, 1.5, dt)
        self.gold = approach(self.gold, self.gold_t, self.gold_rate, dt)
        self.spot = approach(self.spot, self.spot_t, 1.4, dt)
        self.flash = max(0.0, self.flash - dt * 1.8)
        aura_t = 0.0
        if self.state == "blow":
            aura_t = 0.62 * self.charge if self.blow_phase == "holding" else (0.7 * self.wind if self.blow_phase == "release" else 0.0)
        self.aura = approach(self.aura, aura_t, 8.0, dt)

        self.cake_y = CAKE_Y + (1 - ease_out_cubic(self.cake_p)) * 720
        self.update_candles(dt)
        self.smoke.update(dt, self.wind)
        self.motes.update(dt, self.t, self.wind)
        self.gather.update(dt)
        self.burst.update(dt)
        self.windfx.update(dt, self.wind, self.nr)
        self.fw.update(dt, self.state == "celebrate", self.nr)
        self.conf.update(dt, self.t, self.wind)

    def targets(self):
        return np.array([[c.sx, c.fy - 12] for c in self.candles], dtype=float)

    def upd_title(self, dt, space):
        pass

    def upd_intro(self, dt, space):
        ts = self.ts
        self.cake_p = clamp((ts - 0.5) / 3.8)
        for c in self.candles:
            c.reveal = clamp((ts - 4.2 - c.order * 0.3) / 0.55)
        if ts >= 8.6:
            self.set_state("wish")

    def upd_wish(self, dt, space):
        ts = self.ts
        if ts > 1.0:
            rate = min(1.0, (ts - 1.0) / 2.0) * 55
            self.gather.spawn(int(self.nr.poisson(rate * dt)), (400, 570), 150, 330, self.targets(), self.nr)
        if ts >= 10.0:
            self.set_state("blow")

    def upd_blow(self, dt, space):
        active = any(c.state in ("burning", "snuffing") for c in self.candles)
        self.amb_t = 0.2 if active else 0.06
        self.msg_t += dt
        ph = self.blow_phase
        if ph == "ready":
            self.charge = max(0.0, self.charge - dt * 2.0)
            self.wind = approach(self.wind, 0.0, 5.0, dt)
            if space:
                self.blow_phase = "holding"
                self.msg_t = 99.0
        elif ph == "holding":
            self.charge = min(1.0, self.charge + dt / 2.0)
            self.wind = approach(self.wind, 0.95 * smooth(self.charge) + 0.05, 6.0, dt)
            if self.charge > 0.05:
                self.gather.spawn(int(self.nr.poisson(70 * self.charge * dt)), (400, 570), 120, 270,
                                  self.targets(), self.nr)
            if not space:
                self.release_blow()
        else:
            self.rel_t += dt
            self.wind = approach(self.wind, self.gust * math.exp(-self.rel_t * 1.5), 16.0, dt)
            still = []
            for item in self.pending:
                if self.rel_t >= item[0]:
                    item[1].state = "snuffing"
                else:
                    still.append(item)
            self.pending = still
            busy = bool(self.pending) or any(c.state == "snuffing" for c in self.candles)
            if not busy and self.rel_t > 1.1:
                if any(c.state == "burning" for c in self.candles):
                    self.blow_phase = "ready"
                    self.charge = 0.0
                    self.msg = "almost" if self.chosen_count > 0 else "short"
                    self.msg_t = 0.0
                else:
                    self.set_state("reveal")

    def release_blow(self):
        lit = sorted([c for c in self.candles if c.state == "burning"], key=lambda c: c.thr)
        if self.charge >= 0.88:
            chosen = lit
        else:
            chosen = [c for c in lit if c.thr <= self.charge]
        self.chosen_count = len(chosen)
        self.pending = [[0.10 + i * 0.14 + random.uniform(0, 0.05), c] for i, c in enumerate(chosen)]
        self.gust = 0.7 + 0.4 * self.charge
        self.rel_t = 0.0
        self.blow_phase = "release"

    def upd_reveal(self, dt, space):
        ts = self.ts
        if ts >= 1.5 and not self.revealed:
            self.revealed = True
            self.flash = 1.0
            self.gold_t, self.gold_rate = 1.0, 8.0
            self.amb_t, self.amb_rate = 1.0, 7.0
            self.warm_t = 0.6
            self.burst_reveal()
        if ts >= 7.6:
            self.set_state("celebrate")

    def upd_celebrate(self, dt, space):
        self.conf.spawn(int(self.nr.poisson(34 * dt)), -30, -10, self.nr)

    def burst_reveal(self):
        rng = self.nr
        n = 420
        ang = rng.uniform(0, 2 * np.pi, n)
        fast = rng.random(n) < 0.45
        sp = np.where(fast, rng.uniform(420, 860, n), rng.uniform(120, 420, n))
        vel = np.stack([np.cos(ang) * sp, np.sin(ang) * sp * 0.9 - 40], 1)
        pos = np.tile(np.array([400.0, 540.0]), (n, 1)) + rng.normal(0, 6, (n, 2))
        self.burst.add(pos, vel, rng.uniform(1.6, 3.4, n), rng.uniform(0.9, 1.8, n), np.full(n, 45.0),
                       rng.choice([2, 3, 5], n, p=[0.6, 0.3, 0.1]),
                       rng.choice([0, 5, 1, 4], n, p=[0.5, 0.3, 0.15, 0.05]))

    def update_candles(self, dt):
        t = self.t
        for c in self.candles:
            c.sx = CAKE_X0 + c.lx
            c.sy = self.cake_y + c.ly
            c.fy = c.sy - 62.5
            c.flick = 0.86 + 0.14 * c.flicker(t * 1.2)
            if c.state == "idle":
                if c.reveal >= 1.0:
                    c.wait += dt
                    if c.wait > 0.25:
                        c.state = "burning"
            elif c.state == "burning":
                c.f = min(1.0, c.f + dt * 1.7)
            elif c.state == "snuffing":
                c.f -= dt / 0.32
                if c.f <= 0:
                    c.f = 0.0
                    c.state = "out"
                    c.out_t = 0.0
                    self.on_out(c)
            elif c.state == "out":
                c.out_t += dt
                c.smoke_acc += (5.0 + 20.0 * math.exp(-c.out_t / 2.2)) * dt
                n = int(c.smoke_acc)
                if n:
                    c.smoke_acc -= n
                    self.smoke.emit(c.sx + 0.3, c.fy, n, self.nr, 0.17, 5.0)

    def on_out(self, c):
        rng = self.nr
        self.smoke.emit(c.sx, c.fy, 4, rng, 0.30, 7.0, (3.4, 5.0))
        n = 6
        vel = np.stack([rng.uniform(-35, 35, n), -rng.uniform(40, 120, n)], 1)
        self.burst.add(np.tile([c.sx, c.fy], (n, 1)), vel, rng.uniform(0.4, 0.9, n), np.full(n, 2.0),
                       np.full(n, 20.0), np.full(n, 2), np.full(n, 4))

    # ------------------------------------------------------------------ draw
    def blit_center(self, surf, cx, cy, a, scale=1.0):
        if a <= 0.01:
            return
        if scale != 1.0:
            surf = pygame.transform.smoothscale(
                surf, (max(1, int(surf.get_width() * scale)), max(1, int(surf.get_height() * scale))))
        surf.set_alpha(int(255 * clamp(a)))
        self.screen.blit(surf, surf.get_rect(center=(int(cx), int(cy))))

    def draw_cake(self):
        scr = self.screen
        y0 = int(self.cake_y)
        scr.blit(self.refl, (CAKE_X0, y0 + 507))
        scr.blit(self.cake, (CAKE_X0, y0))
        for c in sorted(self.candles, key=lambda c: c.ly):
            r = ease_out_cubic(c.reveal)
            if r <= 0:
                continue
            spr = self.candle_sprites[c.kind]
            dy = (1 - r) * 68
            scr.set_clip(pygame.Rect(int(c.sx) - 14, 0, 28, int(c.sy) + 2))
            scr.blit(spr, (int(c.sx) - 9, int(c.sy) - 65 + int(dy)))
            scr.set_clip(None)

    def apply_lighting(self):
        lm = self.lm
        lm.blit(self.vig, (0, 0))
        a = self.amb
        cool, warm = (0.78, 0.86, 1.0), (1.0, 0.93, 0.82)
        col = tuple(int(clamp(a * lerp(cool[i], warm[i], self.warm), 0, 1) * 255) for i in range(3))
        lm.fill(col, special_flags=pygame.BLEND_RGB_MULT)
        for c in self.candles:
            if c.f > 0.02:
                self.gl_candle.add(lm, c.sx / 2, (c.fy - 14) / 2, 0.26 * c.f * c.flick)
        spot_k = min(1.0, self.spot * 0.8 + self.gold * 0.55)
        if spot_k > 0.02:
            self.gl_spot.add(lm, 200, 295, spot_k)
        pygame.transform.smoothscale(lm, (W, H), self.lm_full)
        self.screen.blit(self.lm_full, (0, 0), special_flags=pygame.BLEND_RGB_MULT)

    def draw_flame(self, c):
        if c.f <= 0.02:
            return
        t = self.t
        wl = clamp(self.wind * (0.85 + 0.3 * math.sin(c.ph[3] + t * 0.7)), 0, 1.2)
        n1 = c.flicker(t)
        n2 = c.flicker(t * 1.31 + 4.0)
        f = c.f
        Hh = 42 * f * (1 + 0.11 * n1 + 0.05 * math.sin(t * 23 + c.ph[3])) * (1 - 0.34 * wl)
        Ww = 7.4 * (0.55 + 0.45 * f) * (1 - 0.1 * wl) * (1 + 0.06 * n2)
        lean = wl * 17 + (n2 * 2.6) * (1 + 2.2 * wl)
        sway = n1 * 1.6 * (1 + 1.5 * wl)
        ox, oy = 48, 100
        fs = self.flame_big
        fs.fill((255, 110, 20, 0))

        def poly(hs, ws, color):
            left, right = [], []
            N = 14
            for i in range(N + 1):
                u = i / N
                w = ws * math.sin(math.pi * u ** 0.62)
                cx = ox + lean * u ** 1.7 + sway * u
                y = oy - hs * u
                left.append((cx - w, y))
                right.append((cx + w, y))
            pts = [(x * 2, y * 2) for x, y in left + right[::-1]]
            pygame.draw.polygon(fs, color, pts)

        poly(Hh * 1.18, Ww * 1.5, (255, 96, 16, 60))
        poly(Hh * 1.08, Ww * 1.22, (255, 140, 28, 130))
        poly(Hh, Ww, (255, 190, 60, 235))
        poly(Hh * 0.72, Ww * 0.66, (255, 232, 150, 255))
        poly(Hh * 0.40, Ww * 0.34, (255, 252, 232, 255))
        pygame.draw.ellipse(fs, (80, 130, 255, 150),
                            pygame.Rect(int((ox - Ww * 0.5) * 2), int((oy - 5) * 2), max(2, int(Ww * 2)), 14))
        pygame.transform.smoothscale(fs, (96, 112), self.flame_small)
        gx, gy = c.sx + lean * 0.45, c.fy - Hh * 0.45
        self.gl_halo.add(self.screen, gx, gy, 0.20 * f * c.flick)
        self.gl_flame.add(self.screen, gx, gy, 0.55 * f * c.flick)
        self.screen.blit(self.flame_small, (int(c.sx) - ox, int(c.fy) - oy))

    def draw(self):
        scr = self.screen
        st, t = self.state, self.t
        scr.blit(self.bg, (0, 0))
        if self.gold > 0.01:
            self.gold_glow.add(scr, W / 2, H / 2, self.gold)
        self.fw.draw(scr, self.bank)
        if st != "title":
            self.draw_cake()
        self.apply_lighting()

        # --- foreground / emissive layers ----------------------------------------
        self.motes.draw(scr, self.bank, t, 0.6 if st == "celebrate" else 1.0)
        if self.aura > 0.02:
            self.gl_aura.add(scr, 400, 565, self.aura * (0.85 + 0.15 * math.sin(t * 9)))
        self.gather.draw(scr, self.bank)
        self.windfx.draw(scr, self.bank, self.wind)
        for c in sorted(self.candles, key=lambda c: c.ly):
            self.draw_flame(c)
            if c.state == "out":
                e = math.exp(-c.out_t / 1.7)
                if e > 0.05:
                    self.gl_ember.add(scr, c.sx, c.fy, 0.9 * e)
                    if e > 0.2:
                        pygame.draw.circle(scr, (255, 130, 60), (int(c.sx), int(c.fy)), 1)
        self.smoke.draw(scr)
        self.burst.draw(scr, self.bank)
        if self.spot > 0.02:
            self.beam.add(scr, 400, 360, self.spot * 0.7)
        if self.flash > 0.01:
            v = self.flash
            scr.fill((int(255 * v * 0.9), int(215 * v * 0.8), int(140 * v * 0.7)), special_flags=pygame.BLEND_RGB_ADD)
        self.conf.draw(scr)
        self.draw_ui()

    def draw_ui(self):
        scr, st, ts, t, tx = self.screen, self.state, self.ts, self.t, self.tx
        if st == "title":
            a = smooth(t / 1.2)
            self.gl_text.add(scr, 400, 470, 0.22 * a)
            self.blit_center(tx["title"], 400, 470, a)
            self.blit_center(tx["title_sub"], 400, 548, smooth((t - 0.8) / 1.0) * 0.9)
            self.blit_center(tx["press_enter"], 400, 700, smooth((t - 1.6) / 0.8) * (0.55 + 0.45 * math.sin(t * 2.4)))
        elif st == "intro":
            a = smooth((ts - 1.8) / 1.2) * (1 - smooth((ts - 7.6) / 0.9))
            self.blit_center(tx["t1"], 400, 170, a)
        elif st == "wish":
            fade = 1 - smooth((ts - 6.0) / 0.6)
            self.blit_center(tx["t2a"], 400, 150, smooth((ts - 0.8) / 1.0) * fade)
            self.blit_center(tx["t2b"], 400, 215, smooth((ts - 2.2) / 1.0) * fade)
            for i, d in enumerate("321"):
                lt = ts - 7.0 - i * 1.0
                if 0 <= lt < 1.0:
                    a = smooth(lt / 0.25) * (1 - smooth((lt - 0.62) / 0.38))
                    self.blit_center(tx["cd" + d], 400, 300, a, lerp(1.35, 1.0, ease_out_cubic(lt / 0.9)))
        elif st == "blow":
            fade_in = smooth(ts / 1.0)
            pulse = 0.6 + 0.4 * math.sin(t * 2.6)
            if self.blow_phase == "holding":
                key = "release" if self.charge >= 0.97 else "keep"
                self.blit_center(tx[key], 400, 1005, 0.6 + 0.4 * math.sin(t * 6) if key == "release" else 0.85)
            elif self.blow_phase == "ready" and self.msg_t < 4.6:
                a = smooth(self.msg_t / 0.3) * (1 - smooth((self.msg_t - 3.8) / 0.8))
                self.blit_center(tx[self.msg], 400, 1005, a)
            elif self.blow_phase == "ready":
                self.blit_center(tx["instr"], 400, 1005, fade_in * pulse)
            # breath meter
            if self.blow_phase != "release":
                x0, x1, y = 250, 550, 1062
                base = 0.35 * fade_in
                pygame.draw.line(scr, scale_col((120, 110, 90), base), (x0, y), (x1, y), 2)
                if self.charge > 0.01:
                    xe = int(lerp(x0, x1, self.charge))
                    pygame.draw.line(scr, (236, 204, 130), (x0, y), (xe, y), 3)
                    self.gl_flame.add(scr, xe, y, 0.7)
        elif st == "reveal":
            if self.revealed:
                tt = ts - 2.3
                self.gl_text.add(scr, 400, 190, 0.25 * smooth(tt / 1.0) * (1 - smooth((ts - 6.8) / 0.8)))
                self.ln_wish.draw(scr, 400, 190, tt, alpha=1 - smooth((ts - 7.0) / 0.6), wave_t=t)
                self.blit_center(tx["sub_wish"], 400, 265, smooth((ts - 3.6) / 1.1) * (1 - smooth((ts - 7.0) / 0.6)))
        elif st == "celebrate":
            fo = 1 - smooth(ts / 0.9)
            if fo > 0.01:
                self.ln_wish.draw(scr, 400, 190, 99, alpha=fo)
                self.blit_center(tx["sub_wish"], 400, 265, fo)
            self.gl_text.add(scr, 400, 995, 0.38 * smooth((ts - 0.3) / 1.2))
            self.ln_happy.draw(scr, 400, 950, ts - 0.5, wave_t=t)
            self.ln_bday.draw(scr, 400, 1035, ts - 0.9, wave_t=t)
            self.blit_center(tx["sub_hb"], 400, 1110, smooth((ts - 2.8) / 1.2))
            if ts > 9.0:
                self.blit_center(tx["replay"], 400, 1148, smooth((ts - 9.0) / 1.0) * (0.5 + 0.5 * math.sin(t * 2.2)))
        if st not in ("celebrate",) or ts < 9.0:
            self.blit_center(tx["footer"], 400, 1176, 0.36)

    # ------------------------------------------------------------------ main loop
    def run(self):
        while True:
            dt = min(self.clock.tick(FPS) / 1000.0, 0.05)
            for e in pygame.event.get():
                if e.type == pygame.QUIT:
                    return
                if e.type == pygame.KEYDOWN:
                    if e.key == pygame.K_ESCAPE:
                        return
                    elif e.key == pygame.K_f:
                        try:
                            pygame.display.toggle_fullscreen()
                        except pygame.error:
                            pass
                    elif e.key == pygame.K_m:
                        audio = getattr(self, "audio", None)
                        if audio is not None:
                            audio.play("chime")
                    elif e.key == pygame.K_r:
                        self.reset("intro")
                    elif e.key in (pygame.K_RETURN, pygame.K_KP_ENTER):
                        self.on_enter()
            self.update(dt)
            self.draw()
            pygame.display.flip()


# --------------------------------------------------------------------------------------
# Procedural audio add-on
# All sound effects are synthesized in memory with NumPy; no external audio files needed.
# The original animation/gameplay code above is kept intact.
# --------------------------------------------------------------------------------------
class ProceduralAudio:
    def __init__(self):
        self.enabled = False
        self.sounds = {}
        try:
            if pygame.mixer.get_init() is None:
                pygame.mixer.init(frequency=44100, size=-16, channels=2, buffer=512)

            mixer_info = pygame.mixer.get_init()
            if mixer_info is None:
                return

            self.sample_rate, sample_format, self.channels = mixer_info
            if sample_format != -16:
                # The mixer is normally initialized as signed 16-bit by the add-on above.
                # Avoid producing incorrectly formatted samples on unusual audio devices.
                return

            pygame.mixer.set_num_channels(24)
            self.sounds = {
                "chime": self._make_sound(self._chime()),
                "confetti": self._make_sound(self._confetti()),
                "launch": self._make_sound(self._rocket()),
                "firework": self._make_sound(self._firework()),
            }
            self.sounds["chime"].set_volume(0.48)
            self.sounds["confetti"].set_volume(0.34)
            self.sounds["launch"].set_volume(0.24)
            self.sounds["firework"].set_volume(0.42)
            self.enabled = True
        except (pygame.error, ValueError, TypeError, AttributeError):
            # Keep the game playable even when the computer has no audio device.
            self.enabled = False
            self.sounds = {}

    def _make_sound(self, mono):
        mono = np.asarray(mono, dtype=np.float32)
        mono = np.clip(mono, -1.0, 1.0)
        if self.channels == 1:
            audio_data = (mono * 32767).astype(np.int16)
        else:
            # Slightly offset the channels for a subtle stereo feel.
            right = np.roll(mono, 7) * 0.96
            audio_data = (np.column_stack((mono, right)) * 32767).astype(np.int16)
        return pygame.sndarray.make_sound(np.ascontiguousarray(audio_data))

    def _time(self, duration):
        count = int(self.sample_rate * duration)
        return np.arange(count, dtype=np.float32) / float(self.sample_rate)

    def _chime(self):
        """A warm, ascending birthday sparkle made from layered bell tones."""
        duration = 2.25
        t = self._time(duration)
        wave = np.zeros_like(t)
        notes = [
            (0.00, 523.25, 0.18),
            (0.16, 659.25, 0.16),
            (0.34, 783.99, 0.16),
            (0.55, 1046.50, 0.15),
            (0.82, 783.99, 0.12),
            (1.02, 1318.51, 0.15),
            (1.28, 1567.98, 0.12),
        ]
        for start, freq, volume in notes:
            local = np.maximum(0.0, t - start)
            active = t >= start
            envelope = np.exp(-3.8 * local) * np.clip(local / 0.012, 0.0, 1.0)
            bell = np.sin(2 * np.pi * freq * local)
            bell += 0.30 * np.sin(2 * np.pi * freq * 2.01 * local)
            bell += 0.10 * np.sin(2 * np.pi * freq * 3.98 * local)
            wave += active * volume * envelope * bell
        return wave * 0.75

    def _confetti(self):
        """A soft paper-like swish with tiny sparkling flecks."""
        duration = 1.05
        t = self._time(duration)
        rng = np.random.default_rng(741)
        noise = rng.normal(0.0, 1.0, len(t)).astype(np.float32)
        smooth_noise = np.convolve(noise, np.ones(31, dtype=np.float32) / 31.0, mode="same")
        airy_noise = noise - smooth_noise
        envelope = np.clip(t / 0.10, 0.0, 1.0) * np.exp(-3.0 * t)
        shimmer = (np.sin(2 * np.pi * (1850 + 500 * t) * t)
                   + 0.45 * np.sin(2 * np.pi * (2780 + 350 * t) * t))
        wave = 0.11 * smooth_noise + 0.045 * airy_noise + 0.018 * shimmer
        return wave * envelope

    def _rocket(self):
        """A short rising whistle and airy rush for each launched rocket."""
        duration = 0.38
        t = self._time(duration)
        rng = np.random.default_rng(193)
        noise = rng.normal(0.0, 1.0, len(t)).astype(np.float32)
        filtered = np.convolve(noise, np.ones(13, dtype=np.float32) / 13.0, mode="same")
        progress = np.clip(t / duration, 0.0, 1.0)
        f0, f1 = 560.0, 1120.0
        phase = 2 * np.pi * (f0 * t + 0.5 * (f1 - f0) * t * progress)
        envelope = np.sin(np.pi * progress) ** 1.25
        whistle = np.sin(phase) * 0.12
        rush = filtered * 0.13
        return (whistle + rush) * envelope

    def _firework(self):
        """A low celebratory boom with a crisp pop and fading crackle."""
        duration = 0.78
        t = self._time(duration)
        rng = np.random.default_rng(927)
        noise = rng.normal(0.0, 1.0, len(t)).astype(np.float32)
        crackle = noise * np.exp(-7.0 * t)
        low_phase = 2 * np.pi * (92.0 * t - 24.0 * t * t)
        boom = np.sin(low_phase) * np.exp(-5.2 * t)
        pop = np.sin(2 * np.pi * 1450.0 * t) * np.exp(-31.0 * t)
        sparkle = np.sin(2 * np.pi * (2400.0 + 900.0 * t) * t) * np.exp(-4.5 * t)
        return 0.30 * crackle + 0.38 * boom + 0.12 * pop + 0.045 * sparkle

    def play(self, name):
        if not self.enabled:
            return
        sound = self.sounds.get(name)
        if sound is not None:
            try:
                sound.play()
            except pygame.error:
                pass


# Initialize the mixer before pygame.init() runs inside the original Game constructor.
_original_game_init = Game.__init__

def _game_init_with_procedural_audio(self):
    try:
        pygame.mixer.pre_init(frequency=44100, size=-16, channels=2, buffer=512)
    except pygame.error:
        pass
    _original_game_init(self)
    self.audio = ProceduralAudio()
    self.fw.audio = self.audio

Game.__init__ = _game_init_with_procedural_audio


# Play the celebratory chime and confetti swish when the final celebration begins.
_original_set_state = Game.set_state

def _set_state_with_celebration_audio(self, name):
    previous_state = getattr(self, "state", None)
    _original_set_state(self, name)
    if name == "celebrate" and previous_state != "celebrate":
        audio = getattr(self, "audio", None)
        if audio is not None:
            audio.play("chime")
            audio.play("confetti")

Game.set_state = _set_state_with_celebration_audio


# Sync the generated sounds with the existing procedural firework animation.
_original_firework_launch = Fireworks.launch

def _firework_launch_with_audio(self, rng):
    _original_firework_launch(self, rng)
    audio = getattr(self, "audio", None)
    if audio is not None:
        audio.play("launch")

Fireworks.launch = _firework_launch_with_audio

_original_firework_explode = Fireworks.explode

def _firework_explode_with_audio(self, x, y, rocket, rng):
    _original_firework_explode(self, x, y, rocket, rng)
    audio = getattr(self, "audio", None)
    if audio is not None:
        audio.play("firework")

Fireworks.explode = _firework_explode_with_audio


def main():
    game = Game()
    game.run()
    pygame.quit()
    sys.exit()



# --------------------------------------------------------------------------------------
# Extra procedural audio cues and a longer wish moment (add-on to the current version)
# All new sounds are synthesized in memory; no external audio files are used.
# --------------------------------------------------------------------------------------

def _extra_countdown_tone(audio, frequency, duration=0.48):
    t = audio._time(duration)
    attack = np.clip(t / 0.012, 0.0, 1.0)
    decay = np.exp(-5.5 * t)
    envelope = attack * decay
    fundamental = np.sin(2.0 * np.pi * frequency * t)
    overtone = 0.28 * np.sin(2.0 * np.pi * frequency * 2.01 * t)
    warmth = 0.10 * np.sin(2.0 * np.pi * frequency * 0.5 * t)
    click = 0.10 * np.sin(2.0 * np.pi * 1750.0 * t) * np.exp(-42.0 * t)
    return (0.20 * (fundamental + overtone + warmth) + click) * envelope


def _extra_breath_loop(audio, duration=1.2):
    """Soft, periodic airy noise designed to loop while SPACE is held."""
    count = int(audio.sample_rate * duration)
    rng = np.random.default_rng(5102)
    noise = rng.normal(0.0, 1.0, count).astype(np.float32)
    spectrum = np.fft.rfft(noise)
    freqs = np.fft.rfftfreq(count, d=1.0 / audio.sample_rate)
    high_pass = 1.0 - np.exp(-((freqs / 170.0) ** 2))
    low_pass = np.exp(-((freqs / 5200.0) ** 2))
    filtered = np.fft.irfft(spectrum * high_pass * low_pass, n=count).astype(np.float32)
    peak = float(np.max(np.abs(filtered))) or 1.0
    t = np.arange(count, dtype=np.float32) / float(audio.sample_rate)
    breath_pulse = 0.88 + 0.12 * np.sin(2.0 * np.pi * 1.8 * t)
    return (filtered / peak) * 0.16 * breath_pulse


def _extra_blow_gust(audio, duration=0.72):
    """A short, airy whoosh heard when the player releases SPACE."""
    t = audio._time(duration)
    rng = np.random.default_rng(5103)
    noise = rng.normal(0.0, 1.0, len(t)).astype(np.float32)
    smooth_noise = np.convolve(noise, np.ones(25, dtype=np.float32) / 25.0, mode="same")
    airy = noise - smooth_noise
    progress = np.clip(t / duration, 0.0, 1.0)
    envelope = np.sin(np.pi * progress) ** 1.25
    low_wind = np.sin(2.0 * np.pi * (115.0 - 45.0 * progress) * t)
    return (0.13 * airy + 0.035 * smooth_noise + 0.055 * low_wind) * envelope


def _extra_snuff(audio, duration=0.34):
    """A tiny pff/hiss sound for each candle as its flame goes out."""
    t = audio._time(duration)
    rng = np.random.default_rng(5104)
    noise = rng.normal(0.0, 1.0, len(t)).astype(np.float32)
    smooth_noise = np.convolve(noise, np.ones(21, dtype=np.float32) / 21.0, mode="same")
    hiss = noise - smooth_noise
    progress = t / duration
    envelope = np.clip(progress / 0.035, 0.0, 1.0) * np.exp(-13.0 * t)
    falling_tone = np.sin(2.0 * np.pi * (620.0 - 310.0 * progress) * t)
    return (0.16 * hiss + 0.055 * falling_tone) * envelope


def _extra_reveal_burst(audio, duration=1.85):
    """A magical boom + sparkling shimmer for the burst before WISH MADE."""
    t = audio._time(duration)
    rng = np.random.default_rng(5105)
    noise = rng.normal(0.0, 1.0, len(t)).astype(np.float32)
    smooth_noise = np.convolve(noise, np.ones(35, dtype=np.float32) / 35.0, mode="same")
    crackle = noise - smooth_noise
    boom = np.sin(2.0 * np.pi * (78.0 * t - 9.0 * t * t)) * np.exp(-3.8 * t)
    airy = smooth_noise * np.exp(-2.8 * t)
    sparkle = np.sin(2.0 * np.pi * (1450.0 + 950.0 * t) * t) * np.exp(-2.6 * t)
    shimmer = np.zeros_like(t)
    for start, freq, strength in ((0.08, 880.0, 0.12), (0.20, 1174.0, 0.10), (0.36, 1568.0, 0.085)):
        local = np.maximum(0.0, t - start)
        active = t >= start
        shimmer += active * strength * np.sin(2.0 * np.pi * freq * local) * np.exp(-3.2 * local)
    return 0.25 * boom + 0.07 * crackle * np.exp(-3.2 * t) + 0.10 * airy + 0.045 * sparkle + shimmer


_original_procedural_audio_init_extra = ProceduralAudio.__init__

def _procedural_audio_init_extra(self):
    _original_procedural_audio_init_extra(self)
    self.breath_channel = None
    if not self.enabled:
        return
    try:
        extra_sounds = {
            "countdown3": self._make_sound(_extra_countdown_tone(self, 523.25)),
            "countdown2": self._make_sound(_extra_countdown_tone(self, 659.25)),
            "countdown1": self._make_sound(_extra_countdown_tone(self, 783.99)),
            "breath_loop": self._make_sound(_extra_breath_loop(self)),
            "blow": self._make_sound(_extra_blow_gust(self)),
            "snuff": self._make_sound(_extra_snuff(self)),
            "reveal": self._make_sound(_extra_reveal_burst(self)),
        }
        self.sounds.update(extra_sounds)
        self.sounds["countdown3"].set_volume(0.34)
        self.sounds["countdown2"].set_volume(0.36)
        self.sounds["countdown1"].set_volume(0.40)
        self.sounds["blow"].set_volume(0.42)
        self.sounds["snuff"].set_volume(0.34)
        self.sounds["reveal"].set_volume(0.48)
        # Reserve a dedicated channel for the looping breath so one-shot sounds
        # do not interrupt it. The mixer is configured for 24 channels above.
        self.breath_channel = pygame.mixer.Channel(23)
        self.breath_channel.set_volume(0.14)
    except (pygame.error, ValueError, TypeError, AttributeError):
        self.breath_channel = None


def _audio_start_breath(self):
    channel = getattr(self, "breath_channel", None)
    sound = self.sounds.get("breath_loop") if getattr(self, "enabled", False) else None
    if channel is not None and sound is not None:
        try:
            channel.play(sound, loops=-1)
        except pygame.error:
            pass


def _audio_stop_breath(self):
    channel = getattr(self, "breath_channel", None)
    if channel is not None:
        try:
            channel.stop()
        except pygame.error:
            pass


ProceduralAudio.__init__ = _procedural_audio_init_extra
ProceduralAudio.start_breath = _audio_start_breath
ProceduralAudio.stop_breath = _audio_stop_breath


# The prompt now stays on screen longer; the countdown appears at 7, 8 and 9 seconds.
# Keep the original particle-gathering behaviour unchanged.
def _upd_wish_with_countdown_audio(self, dt, space):
    ts = self.ts
    if ts > 1.0:
        rate = min(1.0, (ts - 1.0) / 2.0) * 55
        self.gather.spawn(int(self.nr.poisson(rate * dt)), (400, 570), 150, 330, self.targets(), self.nr)

    if not hasattr(self, "_countdown_played"):
        self._countdown_played = set()
    audio = getattr(self, "audio", None)
    for mark, sound_name in ((7.0, "countdown3"), (8.0, "countdown2"), (9.0, "countdown1")):
        if ts >= mark and sound_name not in self._countdown_played:
            self._countdown_played.add(sound_name)
            if audio is not None:
                audio.play(sound_name)

    if ts >= 10.0:
        self.set_state("blow")


Game.upd_wish = _upd_wish_with_countdown_audio


# Reset the countdown whenever a new wish scene begins and stop the breath loop
# whenever the game leaves the candle-blowing state.
_previous_set_state_extra = Game.set_state

def _set_state_with_extra_audio(self, name):
    previous_state = getattr(self, "state", None)
    if name == "wish" and previous_state != "wish":
        self._countdown_played = set()
    if previous_state == "blow" and name != "blow":
        audio = getattr(self, "audio", None)
        if audio is not None:
            audio.stop_breath()
    _previous_set_state_extra(self, name)


Game.set_state = _set_state_with_extra_audio


# Start the soft breath loop while SPACE is held, then play a stronger whoosh on release.
_previous_upd_blow_extra = Game.upd_blow

def _upd_blow_with_breath_audio(self, dt, space):
    previous_phase = self.blow_phase
    _previous_upd_blow_extra(self, dt, space)
    current_phase = self.blow_phase
    audio = getattr(self, "audio", None)
    if audio is None:
        return
    if previous_phase == "ready" and current_phase == "holding":
        audio.start_breath()
    elif previous_phase == "holding" and current_phase == "release":
        audio.stop_breath()
        audio.play("blow")


Game.upd_blow = _upd_blow_with_breath_audio


# Add a small extinguishing puff each time a candle flame actually goes out.
_previous_on_out_extra = Game.on_out

def _on_out_with_snuff_audio(self, candle):
    _previous_on_out_extra(self, candle)
    audio = getattr(self, "audio", None)
    if audio is not None:
        audio.play("snuff")


Game.on_out = _on_out_with_snuff_audio


# The large particle burst happens immediately before the WISH MADE lettering appears.
_previous_burst_reveal_extra = Game.burst_reveal

def _burst_reveal_with_audio(self):
    _previous_burst_reveal_extra(self)
    audio = getattr(self, "audio", None)
    if audio is not None:
        audio.play("reveal")


Game.burst_reveal = _burst_reveal_with_audio


# --------------------------------------------------------------------------------------
# V3 AUDIO FIX
# Important: all add-ons above must be defined BEFORE main() starts the game loop.
# Sounds remain fully procedural: generated in memory with NumPy/Pygame.
# --------------------------------------------------------------------------------------

# Use a known mixer configuration after pygame.init() has run. Some systems silently
# initialize the mixer with an unexpected format/device; V2 also hid that failure.
_original_game_init_v3 = _original_game_init

def _game_init_audio_fixed_v3(self):
    try:
        pygame.mixer.pre_init(frequency=44100, size=-16, channels=2, buffer=512)
    except pygame.error:
        pass

    _original_game_init_v3(self)

    mixer_ready = False
    mixer_errors = []
    for config in (
        dict(frequency=44100, size=-16, channels=2, buffer=512),
        dict(frequency=22050, size=-16, channels=1, buffer=1024),
    ):
        try:
            pygame.mixer.quit()
            pygame.mixer.init(**config)
            mixer_ready = pygame.mixer.get_init() is not None
            if mixer_ready:
                break
        except pygame.error as exc:
            mixer_errors.append(str(exc))

    self.audio = ProceduralAudio()
    self.fw.audio = self.audio

    if self.audio.enabled:
        print("[AUDIO] Efek suara aktif. Tekan M saat game berjalan untuk tes suara.")
    else:
        detail = " | ".join(mixer_errors) if mixer_errors else "Mixer tidak berhasil diinisialisasi."
        print("[AUDIO] Efek suara belum aktif:", detail)
        print("[AUDIO] Periksa output speaker Windows dan pastikan pygame/numpy terpasang.")

Game.__init__ = _game_init_audio_fixed_v3


# Use a fresh/free mixer channel for every cue. V2 used Sound.play() without checking
# channel availability, and several of its levels were very quiet on laptop speakers.
_AUDIO_VOLUMES_V3 = {
    "chime": 0.78,
    "confetti": 0.62,
    "launch": 0.58,
    "firework": 0.82,
    "countdown3": 0.68,
    "countdown2": 0.72,
    "countdown1": 0.78,
    "breath_loop": 0.70,
    "blow": 0.78,
    "snuff": 0.68,
    "reveal": 0.88,
}

def _audio_play_reliable_v3(self, name):
    if not getattr(self, "enabled", False):
        return False
    sound = self.sounds.get(name)
    if sound is None:
        return False
    try:
        sound.set_volume(_AUDIO_VOLUMES_V3.get(name, 0.72))
        channel = pygame.mixer.find_channel()
        if channel is None:
            channel = pygame.mixer.find_channel(True)
        if channel is None:
            return False
        channel.play(sound)
        return True
    except pygame.error as exc:
        if not getattr(self, "_audio_error_reported", False):
            print("[AUDIO] Gagal memutar suara:", exc)
            self._audio_error_reported = True
        return False

ProceduralAudio.play = _audio_play_reliable_v3

# Keep the breath effect audible without overpowering the candle scene.
def _audio_start_breath_v3(self):
    channel = getattr(self, "breath_channel", None)
    sound = self.sounds.get("breath_loop") if getattr(self, "enabled", False) else None
    if channel is not None and sound is not None:
        try:
            channel.set_volume(0.42)
            channel.play(sound, loops=-1)
        except pygame.error as exc:
            if not getattr(self, "_audio_error_reported", False):
                print("[AUDIO] Gagal memutar suara tiupan:", exc)
                self._audio_error_reported = True

ProceduralAudio.start_breath = _audio_start_breath_v3

# Increase available simultaneous channels for candle snuffs + firework bursts.
_original_procedural_audio_init_v3 = ProceduralAudio.__init__

def _procedural_audio_init_reliable_v3(self):
    _original_procedural_audio_init_v3(self)
    if getattr(self, "enabled", False):
        try:
            pygame.mixer.set_num_channels(32)
            if getattr(self, "breath_channel", None) is not None:
                self.breath_channel = pygame.mixer.Channel(31)
                self.breath_channel.set_volume(0.42)
        except pygame.error as exc:
            self.enabled = False
            print("[AUDIO] Tidak dapat menyiapkan channel audio:", exc)

ProceduralAudio.__init__ = _procedural_audio_init_reliable_v3



# --------------------------------------------------------------------------------------
# V4 OPTIONAL CINEMATIC ADD-ONS
# 1) Gentle procedural background music (no external audio files)
# 2) A customizable birthday name
# 3) A larger, timed grand-finale firework sequence
# The existing V3 scenes, controls, animations, and sound cues remain in place.
# --------------------------------------------------------------------------------------

# Change this one value to personalize the birthday message.
BIRTHDAY_NAME = "Someone Special"


def _v4_make_birthday_music(audio, duration=12.0):
    """Create an audible, piano-led instrumental loop using only NumPy/Pygame."""
    sr = audio.sample_rate
    t = audio._time(duration)
    music = np.zeros_like(t, dtype=np.float32)

    # A gentle 80 BPM, four-bar progression in C major.
    beat = 60.0 / 80.0
    bar = beat * 4.0
    chords = [
        (261.63, 329.63, 392.00, 493.88),  # Cmaj7
        (220.00, 261.63, 329.63, 392.00),  # Am7
        (174.61, 220.00, 261.63, 329.63),  # Fmaj7
        (196.00, 246.94, 293.66, 392.00),  # G
    ]
    roots = (130.81, 110.00, 87.31, 98.00)

    def add_pluck(freq, start, length, amplitude):
        i0 = max(0, int(start * sr))
        i1 = min(len(music), int((start + length) * sr))
        if i1 <= i0:
            return
        u = np.arange(i1 - i0, dtype=np.float32) / float(sr)
        # Fast piano-like hammer attack, then a warm natural decay.
        attack = 1.0 - np.exp(-u / 0.006)
        envelope = attack * np.exp(-3.35 * u)
        fundamental = np.sin(2.0 * np.pi * freq * u)
        second = np.sin(2.0 * np.pi * freq * 2.01 * u + 0.08) * np.exp(-1.5 * u)
        third = np.sin(2.0 * np.pi * freq * 3.97 * u + 0.17) * np.exp(-3.0 * u)
        warmth = np.sin(2.0 * np.pi * freq * 0.5 * u) * np.exp(-4.0 * u)
        music[i0:i1] += amplitude * envelope * (fundamental + 0.25 * second + 0.075 * third + 0.08 * warmth)

    # Soft sustained harmonic bed, clearly behind the piano notes.
    for bar_index, chord in enumerate(chords):
        start = int(bar_index * bar * sr)
        end = min(len(t), int((bar_index + 1) * bar * sr))
        local = t[start:end] - bar_index * bar
        pad = np.zeros_like(local)
        for note_index, freq in enumerate(chord):
            phase = note_index * 0.41
            pad += (0.58 / (note_index + 1)) * np.sin(2.0 * np.pi * freq * local + phase)
            pad += (0.09 / (note_index + 1)) * np.sin(2.0 * np.pi * freq * 2.0 * local + phase)
        breathing = 0.88 + 0.12 * np.sin(2.0 * np.pi * 0.16 * local + bar_index * 0.7)
        music[start:end] += 0.050 * (pad / 1.55) * breathing

        # Low, rounded bass note on the first beat of each bar.
        add_pluck(roots[bar_index], bar_index * bar, 2.4, 0.15)

        # Arpeggiated piano motif: this creates a recognisable instrumental melody.
        chord_notes = (chord[0] * 2.0, chord[2] * 2.0, chord[1] * 2.0,
                       chord[3] * 2.0, chord[2] * 2.0, chord[1] * 2.0,
                       chord[0] * 2.0, chord[2] * 2.0)
        for note_index, freq in enumerate(chord_notes):
            note_start = bar_index * bar + note_index * (beat / 2.0) + 0.035
            add_pluck(freq, note_start, 0.68, 0.19 if note_index in (0, 4) else 0.155)

        # A simple, higher piano phrase at the beat, to make the melody stand out.
        melody = (chord[2] * 2.0, chord[3] * 2.0, chord[2] * 2.0, chord[1] * 2.0)
        for beat_index, freq in enumerate(melody):
            note_start = bar_index * bar + beat_index * beat + 0.025
            add_pluck(freq, note_start, 0.86, 0.105)

    # Smooth loop boundaries and protect against clipping.
    edge = min(int(0.30 * sr), len(music) // 2)
    if edge > 1:
        fade_in = np.linspace(0.0, 1.0, edge, dtype=np.float32)
        music[:edge] *= fade_in
        music[-edge:] *= fade_in[::-1]
    peak = float(np.max(np.abs(music))) if len(music) else 0.0
    if peak > 0.0:
        music *= min(1.0, 0.88 / peak)
    return music


def _v4_make_finale_sound(audio, duration=2.6):
    """A layered three-hit celebratory boom with a bright sparkling tail."""
    t = audio._time(duration)
    wave = np.zeros_like(t)
    rng = np.random.default_rng(44029)
    noise = rng.normal(0.0, 1.0, len(t)).astype(np.float32)
    smooth_noise = np.convolve(noise, np.ones(19, dtype=np.float32) / 19.0, mode="same")
    for start, strength in ((0.0, 0.8), (0.34, 0.62), (0.72, 1.0)):
        u = np.maximum(0.0, t - start)
        active = t >= start
        boom = np.sin(2.0 * np.pi * (72.0 * u - 8.0 * u * u)) * np.exp(-3.1 * u)
        pop = np.sin(2.0 * np.pi * 1180.0 * u) * np.exp(-24.0 * u)
        crackle = smooth_noise * np.exp(-3.8 * u)
        wave += active * strength * (0.24 * boom + 0.075 * pop + 0.07 * crackle)
    shimmer = (np.sin(2.0 * np.pi * 1760.0 * t) + 0.55 * np.sin(2.0 * np.pi * 2637.0 * t))
    wave += shimmer * np.exp(-1.65 * t) * 0.035
    return wave


# Extend the already-working V3 audio bank without replacing any existing sounds.
_v4_previous_audio_init = ProceduralAudio.__init__

def _v4_audio_init(self):
    _v4_previous_audio_init(self)
    self.music_sound = None
    self.music_channel = None
    if not getattr(self, "enabled", False):
        return
    try:
        # Reserve channel 0 exclusively for music so dense fireworks SFX cannot steal it.
        pygame.mixer.set_num_channels(max(32, pygame.mixer.get_num_channels()))
        pygame.mixer.set_reserved(1)
        self.music_sound = self._make_sound(_v4_make_birthday_music(self))
        self.music_sound.set_volume(1.0)
        self.sounds["finale"] = self._make_sound(_v4_make_finale_sound(self))
        self.sounds["finale"].set_volume(0.92)
        self.music_channel = pygame.mixer.Channel(0)
    except (pygame.error, ValueError, TypeError, AttributeError) as exc:
        self.music_sound = None
        self.music_channel = None
        if not getattr(self, "_v4_music_error_reported", False):
            print("[MUSIC] Musik latar gagal disiapkan:", exc)
            self._v4_music_error_reported = True

ProceduralAudio.__init__ = _v4_audio_init


def _v4_start_music(self):
    if not getattr(self, "enabled", False):
        print("[MUSIC] Audio mixer belum aktif; musik latar tidak dapat diputar.")
        return False
    channel = getattr(self, "music_channel", None)
    sound = getattr(self, "music_sound", None)
    if channel is None or sound is None:
        print("[MUSIC] Channel atau instrumen musik belum tersedia.")
        return False
    try:
        channel.stop()
        channel.set_volume(0.0)
        channel.play(sound, loops=-1, fade_ms=1400)
        channel.set_volume(0.42)
        if channel.get_busy():
            print("[MUSIC] Instrumental piano/bell sedang diputar berulang.")
            return True
        print("[MUSIC] Channel musik belum berjalan setelah perintah play().")
        return False
    except pygame.error as exc:
        if not getattr(self, "_v4_music_error_reported", False):
            print("[MUSIC] Musik latar gagal diputar:", exc)
            self._v4_music_error_reported = True
        return False


def _v4_set_music_volume(self, volume):
    channel = getattr(self, "music_channel", None)
    if channel is not None:
        try:
            channel.set_volume(float(clamp(volume, 0.0, 1.0)))
        except pygame.error:
            pass

ProceduralAudio.start_music = _v4_start_music
ProceduralAudio.set_music_volume = _v4_set_music_volume
_AUDIO_VOLUMES_V3["finale"] = 0.90


# Personalize the existing title and final subtitle. No original scene is removed.
_v4_previous_build_texts = Game.build_texts

def _v4_build_personalized_texts(self):
    _v4_previous_build_texts(self)
    name = str(BIRTHDAY_NAME).strip() or "Someone Special"
    title_line = f"an interactive birthday surprise for {name}"
    final_line = f"Made with love for {name}."

    title_font_size = 28
    title_font = make_font(title_font_size, italic=True)
    while title_font_size > 20 and title_font.size(title_line)[0] > 700:
        title_font_size -= 1
        title_font = make_font(title_font_size, italic=True)
    final_font_size = 30
    final_font = make_font(final_font_size, italic=True)
    while final_font_size > 20 and final_font.size(final_line)[0] > 700:
        final_font_size -= 1
        final_font = make_font(final_font_size, italic=True)

    self.tx["title_sub"] = render_spaced(title_font, title_line, (244, 234, 214), 0)
    self.tx["sub_hb"] = render_spaced(final_font, final_line, (244, 234, 214), 0)

Game.build_texts = _v4_build_personalized_texts


# Start the music after the V3 audio fix has completed mixer initialization.
_v4_previous_game_init = Game.__init__

def _v4_game_init(self):
    _v4_previous_game_init(self)
    audio = getattr(self, "audio", None)
    if audio is not None:
        started = audio.start_music()
        audio.set_music_volume(0.38)
        print(f"[BIRTHDAY] Pesan personal untuk: {BIRTHDAY_NAME}")
        if not started:
            print("[MUSIC] Musik latar belum aktif. Efek suara game tetap dapat digunakan.")

Game.__init__ = _v4_game_init


# Keep the background music gentle and let it lift slightly for the reveal/celebration.
_v4_previous_set_state = Game.set_state
_V4_MUSIC_LEVELS = {
    "title": 0.32,
    "intro": 0.38,
    "wish": 0.40,
    "blow": 0.30,
    "reveal": 0.44,
    "celebrate": 0.48,
}

def _v4_set_state(self, name):
    previous = getattr(self, "state", None)
    _v4_previous_set_state(self, name)
    audio = getattr(self, "audio", None)
    if audio is not None:
        audio.set_music_volume(_V4_MUSIC_LEVELS.get(name, 0.16))
    if name == "celebrate" and previous != "celebrate":
        self._v4_finale_fired = set()

Game.set_state = _v4_set_state


# Mark special finale rockets so their particle bursts expand farther than normal.
_v4_previous_firework_explode = Fireworks.explode

def _v4_firework_explode(self, x, y, rocket, rng):
    before = len(self.sparks.age)
    _v4_previous_firework_explode(self, x, y, rocket, rng)
    if rocket.get("finale", False):
        self.sparks.v[before:] *= 1.38
        self.sparks.life[before:] *= 1.10

Fireworks.explode = _v4_firework_explode


def _v4_launch_finale_salvo(game, count):
    for i in range(count):
        game.fw.launch(game.nr)  # Uses the existing launch animation and launch sound.
        rocket = game.fw.rockets[-1]
        rocket["finale"] = True
        rocket["kind"] = "peony" if i % 2 == 0 else "ring"
        rocket["ty"] = float((220, 285, 190, 335, 245, 175)[i % 6])


# Three increasingly large salvos build to a final synchronized burst.
_v4_previous_upd_celebrate = Game.upd_celebrate

def _v4_upd_celebrate(self, dt, space):
    _v4_previous_upd_celebrate(self, dt, space)
    if not hasattr(self, "_v4_finale_fired"):
        self._v4_finale_fired = set()
    audio = getattr(self, "audio", None)
    for mark, key, count in (
        (10.5, "salvo_one", 3),
        (11.8, "salvo_two", 4),
        (13.2, "grand_finale", 6),
    ):
        if self.ts >= mark and key not in self._v4_finale_fired:
            self._v4_finale_fired.add(key)
            _v4_launch_finale_salvo(self, count)
            if key == "grand_finale" and audio is not None:
                audio.play("finale")

Game.upd_celebrate = _v4_upd_celebrate



# --------------------------------------------------------------------------------------
# V4.2 GRAND FINALE FIX
# Make the celebratory finale visibly appear in the foreground, not hidden behind the cake.
# This is an additive extension; the original cake, scenes, controls, music, and SFX stay intact.
# --------------------------------------------------------------------------------------

# Keep a separate foreground particle bank for the large finale bursts.
_v42_previous_game_init = Game.__init__

def _v42_game_init(self):
    _v42_previous_game_init(self)
    self._v42_finale_sparks = Sparks()
    self._v42_finale_events = set()

Game.__init__ = _v42_game_init

_v42_previous_reset = Game.reset

def _v42_reset(self, to="intro"):
    _v42_previous_reset(self, to)
    self._v42_finale_sparks = Sparks()
    self._v42_finale_events = set()

Game.reset = _v42_reset

_v42_previous_set_state = Game.set_state

def _v42_set_state(self, name):
    previous = getattr(self, "state", None)
    _v42_previous_set_state(self, name)
    if name == "celebrate" and previous != "celebrate":
        self._v42_finale_events = set()
        if hasattr(self, "_v42_finale_sparks"):
            self._v42_finale_sparks = Sparks()

Game.set_state = _v42_set_state


def _v42_add_firework_burst(game, x, y, count, ring=False):
    """Create a bright, high-visibility burst in a dedicated foreground layer."""
    rng = game.nr
    count = int(count)
    if ring:
        ang = np.linspace(0.0, 2.0 * np.pi, count, endpoint=False)
        ang += float(rng.uniform(0.0, 2.0 * np.pi))
        speed = rng.uniform(175.0, 285.0, count)
    else:
        ang = rng.uniform(0.0, 2.0 * np.pi, count)
        speed = 315.0 * np.sqrt(rng.uniform(0.08, 1.0, count))

    vel = np.stack([np.cos(ang) * speed, np.sin(ang) * speed], axis=1)
    pos = np.tile(np.array([float(x), float(y)]), (count, 1))
    life = rng.uniform(1.35, 2.15, count)
    drag = rng.uniform(1.15, 1.65, count)
    grav = rng.uniform(48.0, 88.0, count)
    size = rng.choice([1, 2, 3], count, p=[0.18, 0.62, 0.20])
    # Mostly gold and white, with a few rose / blue / champagne accents.
    col = rng.choice([0, 1, 2, 3, 4, 5], count,
                     p=[0.34, 0.26, 0.09, 0.07, 0.06, 0.18])
    game._v42_finale_sparks.add(pos, vel, life, drag, grav, size, col)


def _v42_trigger_finale_wave(game, wave_name):
    # Keep the large bursts high in the sky, where the cake cannot cover them.
    waves = {
        "warmup": [
            (115, 175, 100, False),
            (400, 135, 115, True),
            (685, 175, 100, False),
        ],
        "build": [
            (155, 145, 105, True),
            (345, 105, 115, False),
            (555, 135, 105, True),
            (710, 215, 90, False),
        ],
        "grand": [
            (95, 150, 115, False),
            (235, 225, 105, True),
            (365, 115, 125, False),
            (505, 205, 105, True),
            (650, 130, 120, False),
            (735, 255, 95, True),
        ],
    }
    for x, y, count, ring in waves[wave_name]:
        _v42_add_firework_burst(game, x, y, count, ring)

    # Also send a few original rockets upward for the rising-trail effect.
    rocket_count = 2 if wave_name != "grand" else 4
    for i in range(rocket_count):
        game.fw.launch(game.nr)
        rocket = game.fw.rockets[-1]
        rocket["finale"] = True
        rocket["x"] = float((120, 300, 500, 680)[i % 4])
        rocket["y"] = 800.0
        rocket["vy"] = -float(680 + 25 * (i % 2))
        rocket["ty"] = float((155, 205, 125, 235)[i % 4])
        rocket["kind"] = "peony" if i % 2 == 0 else "ring"
        rocket["col"] = "gold" if i % 2 == 0 else "champ"
    game.fw.cool = max(game.fw.cool, 2.8)

    audio = getattr(game, "audio", None)
    if audio is not None:
        if wave_name == "grand":
            audio.play("finale")
            audio.play("firework")
        else:
            audio.play("firework")


# Replace the too-late V4 salvos (10.5 / 11.8 / 13.2 seconds) with three
# earlier, directly visible foreground waves (3.8 / 5.9 / 8.0 seconds).
_v42_previous_upd_celebrate = _v4_previous_upd_celebrate

def _v42_upd_celebrate(self, dt, space):
    _v42_previous_upd_celebrate(self, dt, space)
    if not hasattr(self, "_v42_finale_events"):
        self._v42_finale_events = set()
    for mark, key in (
        (3.8, "warmup"),
        (5.9, "build"),
        (8.0, "grand"),
    ):
        if self.ts >= mark and key not in self._v42_finale_events:
            self._v42_finale_events.add(key)
            _v42_trigger_finale_wave(self, key)

Game.upd_celebrate = _v42_upd_celebrate


_v42_previous_update = Game.update

def _v42_update(self, dt):
    _v42_previous_update(self, dt)
    sparks = getattr(self, "_v42_finale_sparks", None)
    if sparks is not None:
        sparks.update(dt)

Game.update = _v42_update


_v42_previous_draw = Game.draw

def _v42_draw(self):
    _v42_previous_draw(self)
    sparks = getattr(self, "_v42_finale_sparks", None)
    if sparks is None or self.state != "celebrate" or len(sparks.age) == 0:
        return
    # Draw over the cake only in the upper sky band so the finale is unmistakable,
    # while leaving the birthday message and replay prompt untouched.
    old_clip = self.screen.get_clip()
    self.screen.set_clip(pygame.Rect(0, 0, W, 390))
    sparks.draw(self.screen, self.bank, 1.0)
    self.screen.set_clip(old_clip)

Game.draw = _v42_draw



# --------------------------------------------------------------------------------------
# V4.3.5 SMOOTH FLOWING BIRTHDAY BACKGROUND MUSIC ONLY
# Built directly on the known-good V4.2 file. Existing SFX, SFX synthesis, SFX routing,
# countdown, breath, blow, snuff, reveal, confetti, and firework triggers are untouched.
# This patch only replaces the dedicated BGM synthesis on mixer channel 0; all existing SFX remain untouched.
# --------------------------------------------------------------------------------------

def _v432_make_instrumental_music(audio, duration=24.0):
    """A smoother, original birthday-cinematic instrumental loop.

    The arrangement uses a warm piano lead, gently sustained string-like harmony,
    soft bass support, and only occasional celesta accents. Notes have gradual
    attacks and releases, overlapping voices, and room-style reflections so the
    melody does not sound like isolated practice notes. Generated with NumPy only.
    """
    sr = int(audio.sample_rate)
    tempo = 80.0
    beat = 60.0 / tempo
    bar_seconds = beat * 4.0
    bars = 8
    duration = bar_seconds * bars
    count = int(sr * duration)
    music = np.zeros(count, dtype=np.float32)

    # Warm, familiar major-key progression with smooth voice-leading.
    chords = [
        (261.63, 329.63, 392.00, 587.33),   # Cadd9
        (246.94, 293.66, 392.00, 587.33),   # G/B
        (220.00, 261.63, 329.63, 440.00),   # Am7
        (174.61, 220.00, 261.63, 329.63),   # Fmaj7
        (164.81, 196.00, 261.63, 329.63),   # C/E
        (174.61, 220.00, 261.63, 349.23),   # Fadd9
        (196.00, 246.94, 293.66, 349.23),   # G7
        (261.63, 329.63, 392.00, 587.33),   # Cadd9 resolution
    ]
    bass_roots = (130.81, 123.47, 110.00, 87.31, 82.41, 87.31, 98.00, 130.81)

    # A flowing, singable melody. The fourth bar coincides with the Make A Wish scene.
    melody = [
        [(0.00, 392.00, 1.20), (1.20, 523.25, 1.10), (2.30, 659.25, 1.05), (3.25, 587.33, 0.90)],
        [(0.00, 659.25, 1.10), (1.10, 587.33, 1.05), (2.20, 523.25, 1.05), (3.20, 493.88, 0.90)],
        [(0.00, 523.25, 1.15), (1.10, 659.25, 1.10), (2.25, 880.00, 1.00), (3.20, 784.00, 0.90)],
        [(0.00, 659.25, 1.20), (1.15, 783.99, 1.10), (2.25, 1046.50, 1.05), (3.25, 783.99, 0.90)],
        [(0.00, 880.00, 1.15), (1.10, 783.99, 1.10), (2.20, 659.25, 1.05), (3.20, 523.25, 0.90)],
        [(0.00, 698.46, 1.15), (1.10, 880.00, 1.10), (2.25, 783.99, 1.05), (3.25, 659.25, 0.90)],
        [(0.00, 587.33, 1.15), (1.10, 783.99, 1.10), (2.20, 987.77, 1.05), (3.20, 880.00, 0.90)],
        [(0.00, 783.99, 1.15), (1.10, 659.25, 1.10), (2.20, 587.33, 1.05), (3.20, 523.25, 0.90)],
    ]

    def smoothstep(x):
        x = np.clip(x, 0.0, 1.0)
        return x * x * (3.0 - 2.0 * x)

    def add_piano(freq, start_time, note_beats, amp, brightness=1.0):
        # A rounded piano-like voice with a soft hammer onset, natural partial decay,
        # and an overlapping release instead of a hard cutoff.
        note_length = note_beats * beat
        release = 0.38
        i0 = max(0, int(start_time * sr))
        i1 = min(count, int((start_time + note_length + release) * sr))
        if i1 <= i0:
            return
        u = np.arange(i0, i1, dtype=np.float32) / float(sr) - start_time
        attack = 1.0 - np.exp(-u / 0.026)
        release_gate = 1.0 - smoothstep((u - note_length) / release)
        fundamental_decay = np.exp(-0.78 * np.maximum(u, 0.0))
        b = 0.00035
        partials = np.zeros_like(u)
        partial_specs = (
            (1, 1.00, 0.72),
            (2, 0.31 * brightness, 1.45),
            (3, 0.125 * brightness, 2.30),
            (4, 0.052 * brightness, 3.25),
            (5, 0.020 * brightness, 4.25),
        )
        for harmonic, strength, decay_rate in partial_specs:
            inharmonic_freq = freq * harmonic * np.sqrt(1.0 + b * harmonic * harmonic)
            partials += strength * np.sin(2.0 * np.pi * inharmonic_freq * u + 0.035 * harmonic) * np.exp(-decay_rate * np.maximum(u, 0.0))
        # Very subtle unison warmth avoids the thin, single-oscillator keyboard sound.
        unison = 0.10 * np.sin(2.0 * np.pi * freq * 1.0018 * u + 0.14)
        envelope = attack * release_gate * fundamental_decay
        music[i0:i1] += (amp * envelope * (partials + unison)).astype(np.float32)

    def add_strings(freq, start_time, length, amp):
        # Two gently detuned bowed voices with slow attack/release and a restrained vibrato.
        release = 0.66
        i0 = max(0, int(start_time * sr))
        i1 = min(count, int((start_time + length + release) * sr))
        if i1 <= i0:
            return
        u = np.arange(i0, i1, dtype=np.float32) / float(sr) - start_time
        attack = 1.0 - np.exp(-np.maximum(u, 0.0) / 0.62)
        release_gate = 1.0 - smoothstep((u - length) / release)
        vibrato = 0.004 * np.sin(2.0 * np.pi * 4.6 * np.maximum(u, 0.0))
        base_phase = 2.0 * np.pi * freq * np.maximum(u, 0.0) + vibrato
        voice_a = np.sin(base_phase) + 0.15 * np.sin(2.0 * base_phase + 0.16)
        voice_b = np.sin(base_phase * 1.0032 + 0.21) + 0.11 * np.sin(2.0 * base_phase * 1.0032 + 0.26)
        voice_c = np.sin(base_phase * 0.9975 - 0.19)
        breath = 0.96 + 0.04 * np.sin(2.0 * np.pi * 0.19 * np.maximum(u, 0.0))
        envelope = attack * release_gate * breath
        music[i0:i1] += (amp * envelope * (0.53 * voice_a + 0.30 * voice_b + 0.17 * voice_c)).astype(np.float32)

    def add_bass(freq, start_time, length, amp):
        release = 0.42
        i0 = max(0, int(start_time * sr))
        i1 = min(count, int((start_time + length + release) * sr))
        if i1 <= i0:
            return
        u = np.arange(i0, i1, dtype=np.float32) / float(sr) - start_time
        attack = 1.0 - np.exp(-np.maximum(u, 0.0) / 0.075)
        release_gate = 1.0 - smoothstep((u - length) / release)
        body = np.sin(2.0 * np.pi * freq * np.maximum(u, 0.0))
        body += 0.16 * np.sin(2.0 * np.pi * freq * 2.0 * np.maximum(u, 0.0) + 0.08)
        body += 0.035 * np.sin(2.0 * np.pi * freq * 3.0 * np.maximum(u, 0.0) + 0.16)
        envelope = attack * release_gate * np.exp(-0.26 * np.maximum(u, 0.0))
        music[i0:i1] += (amp * envelope * body).astype(np.float32)

    def add_celesta(freq, start_time, amp=0.008):
        # Sparse, soft celesta shimmer only at the end of selected phrases.
        length = 1.35
        i0 = max(0, int(start_time * sr))
        i1 = min(count, int((start_time + length) * sr))
        if i1 <= i0:
            return
        u = np.arange(i0, i1, dtype=np.float32) / float(sr) - start_time
        attack = 1.0 - np.exp(-np.maximum(u, 0.0) / 0.018)
        envelope = attack * np.exp(-2.15 * np.maximum(u, 0.0))
        tone = np.sin(2.0 * np.pi * freq * u)
        tone += 0.13 * np.sin(2.0 * np.pi * freq * 2.72 * u + 0.12)
        tone += 0.035 * np.sin(2.0 * np.pi * freq * 5.18 * u + 0.24)
        music[i0:i1] += (amp * envelope * tone).astype(np.float32)

    for bar_index, chord in enumerate(chords):
        bar_start = bar_index * bar_seconds
        # Pads overlap neighbouring bars to create a continuous harmonic bed.
        pad_start = bar_start - 0.34
        pad_length = bar_seconds + 0.68
        if bar_index < 3:
            pad_amp = 0.018
        elif bar_index in (3, 4):
            pad_amp = 0.026
        else:
            pad_amp = 0.022
        for note_index, freq in enumerate(chord):
            voice_amp = pad_amp * (0.78 if note_index == 3 else 1.0)
            add_strings(freq, pad_start, pad_length, voice_amp)

        # Soft chord voicings: two broad touches per bar, not a constant plinking pattern.
        chord_amp = 0.026 if bar_index not in (3, 4) else 0.034
        for note_index, freq in enumerate(chord[:3]):
            add_piano(freq, bar_start + 0.04 + note_index * 0.018, 1.82, chord_amp / (1.0 + note_index * 0.14), 0.78)
            add_piano(freq * 2.0, bar_start + beat * 2.05 + note_index * 0.022, 1.48, chord_amp * 0.48, 0.65)

        # A rounded bass foundation sustains underneath the full measure.
        add_bass(bass_roots[bar_index], bar_start + 0.01, 3.55, 0.078 if bar_index < 3 else 0.088)
        # A quiet fifth on beat three adds forward motion without a busy ostinato.
        fifth = bass_roots[bar_index] * 1.5
        add_bass(fifth, bar_start + beat * 2.0, 1.62, 0.027)

        # Main piano phrase; the Make A Wish passage receives a gentle lift.
        for beat_offset, freq, note_beats in melody[bar_index]:
            if bar_index < 3:
                melody_amp = 0.078
            elif bar_index in (3, 4):
                melody_amp = 0.133
            else:
                melody_amp = 0.096
            add_piano(freq, bar_start + beat * beat_offset + 0.012, note_beats, melody_amp, 1.08)

        # Only a few delicate celesta notes at phrase ends, never on every note.
        if bar_index in (1, 3, 5, 7):
            celesta_note = (783.99, 1046.50, 880.00, 1046.50)[(bar_index // 2) % 4]
            add_celesta(celesta_note, bar_start + beat * 3.05, 0.0075 if bar_index != 3 else 0.010)

    # Small warm room reflections. Circular delays preserve the loop seam and add space
    # without making a separate echo that can sound like repeated or broken notes.
    dry = music.copy()
    for delay_seconds, gain in ((0.075, 0.12), (0.132, 0.085), (0.207, 0.060), (0.291, 0.040), (0.386, 0.025)):
        delay = int(delay_seconds * sr)
        music += np.roll(dry, delay) * gain

    # Gentle saturation rounds peaks and keeps the piano/string blend cohesive.
    music = np.tanh(music * 1.35).astype(np.float32)
    peak = float(np.max(np.abs(music))) if len(music) else 0.0
    if peak > 0.0:
        music *= 0.82 / peak
    return np.clip(music, -0.88, 0.88).astype(np.float32)


# Store user-facing music level requests without modifying the SFX sound bank.
def _v432_request_bgm_level(self, volume):
    self._v432_requested_bgm_level = float(clamp(volume, 0.0, 1.0))

ProceduralAudio.set_music_volume = _v432_request_bgm_level


# Initialise / start the new music after V4.2 has completed its original audio setup.
_v432_previous_game_init = Game.__init__

def _v432_game_init(self):
    _v432_previous_game_init(self)
    audio = getattr(self, "audio", None)
    if audio is None or not getattr(audio, "enabled", False):
        print("[MUSIC] BGM tidak dapat dimulai karena audio mixer tidak aktif.")
        return
    channel = getattr(audio, "music_channel", None)
    if channel is None:
        print("[MUSIC] Channel khusus BGM tidak tersedia.")
        return
    try:
        # Channel 0 is already reserved by V4.2 for BGM. SFX continue on other channels.
        new_sound = audio._make_sound(_v432_make_instrumental_music(audio))
        new_sound.set_volume(1.0)
        channel.stop()
        audio.music_sound = new_sound
        channel.play(new_sound, loops=-1)
        channel.set_volume(0.0)  # Starts muted only on the title screen; fades up in Intro.
        self._v432_bgm_current = 0.0
        self._v432_bgm_target = 0.0
        self._v432_bgm_ready = True
        print("[MUSIC] Magical cinematic birthday instrumental (piano + music box + soft strings) siap pada channel khusus BGM.")
    except (pygame.error, ValueError, TypeError, AttributeError) as exc:
        self._v432_bgm_ready = False
        print("[MUSIC] Gagal menyiapkan instrumental:", exc)

Game.__init__ = _v432_game_init


def _v432_bgm_target_for_scene(game):
    """Scene-aware BGM levels; these values affect only the dedicated music channel."""
    state = game.state
    scene_time = game.ts
    if state == "title":
        return 0.0
    if state == "intro":
        return 0.34
    if state == "wish":
        # Let the birthday-style piano clearly accompany "Make a Wish".
        # Fade it down later so countdown chimes and the breath effect remain distinct.
        if scene_time < 4.8:
            return 0.40
        if scene_time < 6.8:
            return lerp(0.40, 0.26, smooth((scene_time - 4.8) / 2.0))
        return 0.17
    if state == "blow":
        # Keep the instrumental tucked well behind breath, blow and candle-snuff cues.
        return 0.045
    if state == "reveal":
        return 0.32 * smooth((scene_time - 1.4) / 1.8)
    if state == "celebrate":
        # Warm, audible birthday accompaniment; duck only during the three firework waves.
        for mark in (3.8, 5.9, 8.0):
            if mark <= scene_time < mark + 0.95:
                return 0.12
        return 0.34
    return 0.0


_v432_previous_update = Game.update

def _v432_update_music_only(self, dt):
    # Run the full V4.2 game update first. No SFX methods or triggers are replaced.
    _v432_previous_update(self, dt)
    audio = getattr(self, "audio", None)
    if audio is None or not getattr(audio, "enabled", False):
        return
    channel = getattr(audio, "music_channel", None)
    sound = getattr(audio, "music_sound", None)
    if channel is None or sound is None:
        return
    try:
        # Recover the dedicated BGM loop if an audio device interrupted it.
        if not channel.get_busy():
            channel.play(sound, loops=-1)
            channel.set_volume(0.0)
            self._v432_bgm_current = 0.0
        target = _v432_bgm_target_for_scene(self)
        current = float(getattr(self, "_v432_bgm_current", 0.0))
        # Smooth musical transitions: fade down promptly, fade up more gently.
        rate = 3.2 if target < current else 0.85
        current = approach(current, target, rate, dt)
        self._v432_bgm_current = current
        channel.set_volume(current)
    except pygame.error as exc:
        if not getattr(self, "_v432_bgm_error_reported", False):
            print("[MUSIC] Pemutaran BGM terhenti:", exc)
            self._v432_bgm_error_reported = True

Game.update = _v432_update_music_only


# V4.3.4 BGM timing refinement only: begin the new instrumental from bar one at Intro.
# No sound-effect channels, synthesis functions, or playback triggers are modified.
_v433_previous_set_state = Game.set_state

def _v433_set_state_restart_bgm_on_intro(self, name):
    previous_state = getattr(self, "state", None)
    _v433_previous_set_state(self, name)
    if name == "intro" and previous_state != "intro":
        audio = getattr(self, "audio", None)
        channel = getattr(audio, "music_channel", None) if audio is not None else None
        sound = getattr(audio, "music_sound", None) if audio is not None else None
        if channel is not None and sound is not None:
            try:
                channel.stop()
                channel.set_volume(0.0)
                channel.play(sound, loops=-1)
                self._v432_bgm_current = 0.0
            except pygame.error as exc:
                if not getattr(self, "_v433_bgm_restart_error_reported", False):
                    print("[MUSIC] Tidak dapat menyelaraskan awal musik dengan Intro:", exc)
                    self._v433_bgm_restart_error_reported = True

Game.set_state = _v433_set_state_restart_bgm_on_intro


# Final entry point must stay after the BGM-only patch so the correct update/init wrappers run.

# --------------------------------------------------------------------------------------
# V4.3.6 ADDITIVE PERSONAL BIRTHDAY EXPERIENCE
# Built on the approved V4.3.5 baseline.
# Adds: opening surprise envelope, personal birthday message, and a final saveable card.
# IMPORTANT: This patch does not replace or edit the existing music generator, music
# channel, SFX bank, SFX synthesis, SFX triggers, candle logic, or firework logic.
# --------------------------------------------------------------------------------------

# Personalize these two values. BIRTHDAY_NAME is also used by the existing V4.3.5 title.
BIRTHDAY_MESSAGE = "May your days be filled with happiness, love, and beautiful memories."


def _v436_draw_centered_text(surface, text, center, font, color, alpha=255):
    rendered = font.render(str(text), True, color).convert_alpha()
    rendered.set_alpha(int(clamp(alpha, 0, 255)))
    surface.blit(rendered, rendered.get_rect(center=(int(center[0]), int(center[1]))))
    return rendered.get_rect(center=(int(center[0]), int(center[1])))


def _v436_wrap_text(text, font, max_width):
    words = str(text).split()
    if not words:
        return [""]
    lines = []
    current = words[0]
    for word in words[1:]:
        candidate = current + " " + word
        if font.size(candidate)[0] <= max_width:
            current = candidate
        else:
            lines.append(current)
            current = word
    lines.append(current)
    return lines


def _v436_safe_filename(name):
    cleaned = "".join(ch.lower() if ch.isalnum() else "_" for ch in str(name).strip())
    while "__" in cleaned:
        cleaned = cleaned.replace("__", "_")
    cleaned = cleaned.strip("_") or "someone_special"
    return "birthday_card_" + cleaned + ".png"


def _v436_draw_envelope(game):
    """Draw a keyboard-openable birthday envelope before the existing title screen."""
    scr = game.screen
    scr.blit(game.bg, (0, 0))

    # Quietly dim the original starry background without changing its source surface.
    veil = pygame.Surface((W, H), pygame.SRCALPHA)
    veil.fill((3, 6, 22, 118))
    scr.blit(veil, (0, 0))

    t = float(getattr(game, "_v436_envelope_time", 0.0))
    opening = bool(getattr(game, "_v436_envelope_opening", False))
    progress = smooth(t / 1.15) if opening else 0.0
    name = str(BIRTHDAY_NAME).strip() or "Someone Special"

    # Soft gold aura and a small, restrained star field.
    aura = pygame.Surface((W, H), pygame.SRCALPHA)
    pygame.draw.ellipse(aura, (214, 178, 96, 25), pygame.Rect(115, 330, 570, 600))
    scr.blit(aura, (0, 0))
    for i in range(34):
        sx = int((i * 137 + 53) % W)
        sy = int((i * 211 + 97) % H)
        twinkle = 0.45 + 0.55 * (0.5 + 0.5 * math.sin(game.t * 1.7 + i * 1.13))
        radius = 1 if i % 4 else 2
        col = (int(150 + 90 * twinkle), int(135 + 85 * twinkle), int(95 + 105 * twinkle))
        pygame.draw.circle(scr, col, (sx, sy), radius)

    title_font = make_font(30, bold=True)
    small_font = make_font(22, italic=True)
    label_font = make_font(18, bold=True)
    _v436_draw_centered_text(scr, "A LITTLE SURPRISE", (400, 295), title_font, (248, 226, 170))
    _v436_draw_centered_text(scr, f"PREPARED ESPECIALLY FOR {name.upper()}", (400, 342), small_font, (236, 220, 184))

    # Envelope drop shadow.
    shadow = pygame.Surface((520, 350), pygame.SRCALPHA)
    pygame.draw.ellipse(shadow, (0, 0, 0, 105), pygame.Rect(25, 285, 470, 45))
    scr.blit(shadow, (140, 470))

    left, top, right, bottom = 175, 475, 625, 755
    envelope_rect = pygame.Rect(left, top, right - left, bottom - top)
    pygame.draw.rect(scr, (13, 25, 59), envelope_rect)
    pygame.draw.rect(scr, (214, 178, 96), envelope_rect, 3)

    # The letter rises during the opening animation.
    letter_y = int(500 - 185 * progress)
    letter_rect = pygame.Rect(225, letter_y, 350, 220)
    pygame.draw.rect(scr, (246, 238, 218), letter_rect)
    pygame.draw.rect(scr, (214, 178, 96), letter_rect, 2)
    _v436_draw_centered_text(scr, "A WISH FOR YOU", (400, letter_y + 58), make_font(24, bold=True), (116, 83, 35))
    pygame.draw.line(scr, (196, 165, 112), (278, letter_y + 100), (522, letter_y + 100), 2)
    pygame.draw.line(scr, (218, 196, 156), (300, letter_y + 124), (500, letter_y + 124), 2)
    pygame.draw.line(scr, (218, 196, 156), (326, letter_y + 145), (474, letter_y + 145), 2)

    # Front folds keep the letter tucked into the envelope until it opens.
    pygame.draw.polygon(scr, (24, 43, 84), [(left, 575), (400, 735), (right, 575), (right, bottom), (left, bottom)])
    pygame.draw.polygon(scr, (214, 178, 96), [(left, 575), (400, 735), (right, 575)], 2)

    # The upper flap pivots upward as ENTER is pressed.
    flap_tip_y = int(610 - 220 * progress)
    flap_col = (38, 60, 105) if progress < 0.55 else (28, 47, 86)
    pygame.draw.polygon(scr, flap_col, [(left, top), (right, top), (400, flap_tip_y)])
    pygame.draw.polygon(scr, (236, 208, 140), [(left, top), (right, top), (400, flap_tip_y)], 3)

    # Gold seal fades as the envelope opens.
    seal_alpha = int(255 * (1.0 - progress))
    seal = pygame.Surface((72, 72), pygame.SRCALPHA)
    pygame.draw.circle(seal, (174, 128, 48, seal_alpha), (36, 36), 29)
    pygame.draw.circle(seal, (250, 221, 151, seal_alpha), (36, 36), 23, 3)
    pygame.draw.circle(seal, (250, 235, 198, seal_alpha), (36, 36), 5)
    scr.blit(seal, (364, 576))

    if opening:
        prompt = "OPENING YOUR SURPRISE..." if progress < 0.9 else ""
    else:
        prompt = "PRESS ENTER TO OPEN"
    if prompt:
        pulse = 0.72 + 0.28 * math.sin(game.t * 2.5)
        _v436_draw_centered_text(scr, prompt, (400, 865), label_font,
                                 (255, 226, 160), int(255 * pulse))
    _v436_draw_centered_text(scr, "A MOMENT MADE JUST FOR YOU", (400, 915), small_font,
                             (190, 184, 166), 210)


def _v436_draw_final_card(game):
    """Draw the closing birthday card and save a PNG once the fade-in completes."""
    scr = game.screen
    fade = smooth((game.ts - 15.0) / 0.95)
    if fade <= 0.0:
        return

    overlay = pygame.Surface((W, H), pygame.SRCALPHA)
    overlay.fill((4, 8, 27, int(238 * fade)))
    scr.blit(overlay, (0, 0))

    # Double-line frame with restrained corner ornaments.
    margin = 42
    frame_alpha = int(255 * fade)
    gold = (222, 190, 116)
    pale = (246, 232, 195)
    pygame.draw.rect(scr, gold, pygame.Rect(margin, margin, W - 2 * margin, H - 2 * margin), 2)
    pygame.draw.rect(scr, (145, 119, 73), pygame.Rect(margin + 12, margin + 12, W - 2 * (margin + 12), H - 2 * (margin + 12)), 1)

    for x in (78, W - 78):
        for y in (78, H - 78):
            pygame.draw.circle(scr, gold, (x, y), 5)
            pygame.draw.circle(scr, pale, (x, y), 11, 1)
            pygame.draw.line(scr, gold, (x - 17, y), (x + 17, y), 1)
            pygame.draw.line(scr, gold, (x, y - 17), (x, y + 17), 1)

    # Background stars, softly fading with the card.
    for i in range(44):
        sx = int((i * 173 + 89) % W)
        sy = int((i * 257 + 41) % H)
        twinkle = 0.55 + 0.45 * math.sin(game.t * 1.25 + i * 0.83)
        col = (int(138 + 80 * twinkle), int(126 + 76 * twinkle), int(90 + 75 * twinkle))
        pygame.draw.circle(scr, col, (sx, sy), 1 if i % 4 else 2)

    title_font = make_font(28, bold=True)
    birthday_font = make_font(68, bold=True)
    name_size = 58
    name_font = make_font(name_size, italic=True)
    name = str(BIRTHDAY_NAME).strip() or "Someone Special"
    while name_size > 34 and name_font.size(name)[0] > 650:
        name_size -= 2
        name_font = make_font(name_size, italic=True)

    _v436_draw_centered_text(scr, "A LITTLE WISH FOR YOU", (400, 245), title_font, pale, frame_alpha)
    pygame.draw.line(scr, gold, (250, 290), (550, 290), 2)
    _v436_draw_centered_text(scr, "HAPPY BIRTHDAY", (400, 405), birthday_font,
                             (241, 208, 132), frame_alpha)
    _v436_draw_centered_text(scr, name, (400, 500), name_font, (250, 239, 211), frame_alpha)

    message_font = make_font(26, italic=True)
    message = str(BIRTHDAY_MESSAGE).strip() or "Wishing you a beautiful year ahead."
    lines = _v436_wrap_text(message, message_font, 610)
    # Keep a long custom message readable and within the card.
    if len(lines) > 4:
        message_font = make_font(23, italic=True)
        lines = _v436_wrap_text(message, message_font, 630)
    line_gap = message_font.get_linesize() + 12
    start_y = 650 - (len(lines) - 1) * line_gap / 2
    for index, line in enumerate(lines[:5]):
        _v436_draw_centered_text(scr, line, (400, int(start_y + index * line_gap)),
                                 message_font, (235, 225, 205), frame_alpha)

    pygame.draw.line(scr, (145, 119, 73), (285, 810), (515, 810), 1)
    _v436_draw_centered_text(scr, "MADE WITH LOVE, JUST FOR YOU", (400, 865),
                             make_font(20, bold=True), (222, 190, 116), frame_alpha)
    _v436_draw_centered_text(scr, "Your birthday card is ready", (400, 1010),
                             make_font(22, italic=True), (222, 213, 190), frame_alpha)
    _v436_draw_centered_text(scr, "Press R to replay your birthday surprise", (400, 1070),
                             make_font(19), (188, 180, 158), frame_alpha)

    # Save only after the card is fully visible, so the PNG is not a half-faded screenshot.
    if fade >= 0.995 and not getattr(game, "_v436_card_saved", False):
        filename = _v436_safe_filename(name)
        try:
            pygame.image.save(scr.copy(), filename)
            game._v436_card_saved = True
            game._v436_card_filename = filename
            print(f"[BIRTHDAY CARD] Kartu ulang tahun disimpan: {filename}")
        except (pygame.error, OSError) as exc:
            game._v436_card_saved = False
            game._v436_card_save_error = str(exc)
            print("[BIRTHDAY CARD] Gagal menyimpan kartu:", exc)

    status = getattr(game, "_v436_card_filename", "")
    if status and getattr(game, "_v436_card_saved", False):
        _v436_draw_centered_text(scr, f"SAVED: {status}", (400, 1120),
                                 make_font(15), (194, 185, 160), frame_alpha)
    elif getattr(game, "_v436_card_save_error", ""):
        _v436_draw_centered_text(scr, "CARD DISPLAYED - SAVE FAILED", (400, 1120),
                                 make_font(15), (236, 175, 145), frame_alpha)


# Start with one additional envelope screen. The original title and game sequence remain next.
_v436_previous_game_init = Game.__init__

def _v436_game_init(self):
    _v436_previous_game_init(self)
    self._v436_envelope_visible = True
    self._v436_envelope_opening = False
    self._v436_envelope_time = 0.0
    self._v436_card_saved = False
    self._v436_card_filename = ""
    self._v436_card_save_error = ""

Game.__init__ = _v436_game_init


# R keeps its original replay behavior; a replay returns to the existing intro, not the envelope.
_v436_previous_reset = Game.reset

def _v436_reset(self, to="intro"):
    _v436_previous_reset(self, to)
    self._v436_envelope_visible = False
    self._v436_envelope_opening = False
    self._v436_envelope_time = 0.0
    self._v436_card_saved = False
    self._v436_card_filename = ""
    self._v436_card_save_error = ""

Game.reset = _v436_reset


# ENTER opens the envelope first. A second ENTER on the original title starts the original game.
_v436_previous_on_enter = Game.on_enter

def _v436_on_enter(self):
    if getattr(self, "_v436_envelope_visible", False):
        if not getattr(self, "_v436_envelope_opening", False):
            self._v436_envelope_opening = True
            self._v436_envelope_time = 0.0
        return
    _v436_previous_on_enter(self)

Game.on_enter = _v436_on_enter


# Keep the existing update (including BGM fade and all effects) and only time the envelope.
_v436_previous_update = Game.update

def _v436_update(self, dt):
    _v436_previous_update(self, dt)
    if getattr(self, "_v436_envelope_opening", False):
        self._v436_envelope_time += dt
        if self._v436_envelope_time >= 1.15:
            self._v436_envelope_opening = False
            self._v436_envelope_visible = False
            # Restart the original title entrance animation cleanly after the envelope.
            self.t = 0.0
            self.ts = 0.0

Game.update = _v436_update


# Keep the existing UI untouched except while the new envelope screen is visible.
_v436_previous_draw_ui = Game.draw_ui

def _v436_draw_ui(self):
    if getattr(self, "_v436_envelope_visible", False):
        _v436_draw_envelope(self)
        return
    _v436_previous_draw_ui(self)

Game.draw_ui = _v436_draw_ui


# Draw the final card only after the existing grand finale and birthday celebration have played.
_v436_previous_draw = Game.draw

def _v436_draw(self):
    _v436_previous_draw(self)
    if self.state == "celebrate" and self.ts >= 15.0:
        _v436_draw_final_card(self)

Game.draw = _v436_draw





# --------------------------------------------------------------------------------------
# V4.3.7 presentation fixes ONLY: hold WISH MADE longer and keep final birthday card visible.
# The existing music generator, audio effects, gameplay, and animation systems are untouched.
# --------------------------------------------------------------------------------------
_v437_previous_draw_ui = Game.draw_ui

def _v437_draw_ui(self):
    _v437_previous_draw_ui(self)
    # Keep WISH MADE on screen during the opening of the celebration instead of
    # allowing the original 0.9-second fade to make it disappear immediately.
    if self.state == "celebrate" and self.ts < 5.2 and not getattr(self, "_v437_card_mode", False):
        hold_alpha = 1.0 - smooth((self.ts - 3.7) / 1.5)
        if hold_alpha > 0.01:
            self.gl_text.add(self.screen, 400, 190, 0.28 * hold_alpha)
            self.ln_wish.draw(self.screen, 400, 190, 99, alpha=hold_alpha, wave_t=self.t)
            self.blit_center(self.tx["sub_wish"], 400, 265, hold_alpha)

Game.draw_ui = _v437_draw_ui

_v437_previous_update = Game.update

def _v437_update(self, dt):
    _v437_previous_update(self, dt)
    # Wait until the celebration and fireworks have had plenty of time, then
    # switch to a persistent card screen. It stays until the user presses R or ESC.
    if self.state == "celebrate" and self.ts >= 18.0:
        self._v437_card_mode = True

Game.update = _v437_update

_v437_previous_reset = Game.reset

def _v437_reset(self, to="intro"):
    _v437_previous_reset(self, to)
    self._v437_card_mode = False

Game.reset = _v437_reset

_v437_previous_draw = Game.draw

def _v437_draw(self):
    _v437_previous_draw(self)
    if getattr(self, "_v437_card_mode", False):
        # Draw the complete card at full opacity and keep it on screen.
        # The existing helper also creates the PNG once the card is fully visible.
        original_ts = self.ts
        try:
            self.ts = 16.0
            _v436_draw_final_card(self)
            _v436_draw_centered_text(self.screen, "PRESS R TO REPLAY  •  ESC TO EXIT",
                                     (400, 1160), make_font(18), (222, 190, 116), 255)
        finally:
            self.ts = original_ts

Game.draw = _v437_draw


# --------------------------------------------------------------------------------------
# V4.3.8 ENVELOPE ANIMATION POLISH
# Replaces only the introductory envelope animation and its transition to the title.
# The existing music, sound effects, birthday sequence, and final card are untouched.
# --------------------------------------------------------------------------------------

def _v438_ease(x):
    """Smooth cubic ease-in/ease-out, clamped to the animation interval."""
    x = clamp(float(x), 0.0, 1.0)
    return x * x * (3.0 - 2.0 * x)


def _v438_draw_envelope(game):
    """Show a fully closed envelope first, then open the flap before slowly lifting the letter."""
    scr = game.screen
    scr.blit(game.bg, (0, 0))

    elapsed = float(getattr(game, "_v438_envelope_elapsed", 0.0))
    opening = bool(getattr(game, "_v436_envelope_opening", False))
    name = str(BIRTHDAY_NAME).strip() or "Someone Special"
    bob = (1.0 - _v438_ease(elapsed / 0.60)) * math.sin(game.t * 1.25) * 2.0 if not opening else 0.0
    dy = int(round(bob))

    # Soft night-sky atmosphere.
    veil = pygame.Surface((W, H), pygame.SRCALPHA)
    veil.fill((3, 6, 22, 122))
    scr.blit(veil, (0, 0))
    aura = pygame.Surface((W, H), pygame.SRCALPHA)
    pulse = 0.90 + 0.10 * math.sin(game.t * 1.6)
    pygame.draw.ellipse(aura, (225, 187, 105, int(23 * pulse)), pygame.Rect(120, 335, 560, 600))
    pygame.draw.ellipse(aura, (225, 187, 105, int(11 * pulse)), pygame.Rect(175, 395, 450, 475))
    scr.blit(aura, (0, 0))

    for i in range(38):
        sx = int((i * 137 + 53) % W)
        sy = int((i * 211 + 97) % H)
        twinkle = 0.5 + 0.5 * math.sin(game.t * 1.8 + i * 1.13)
        radius = 1 if i % 4 else 2
        col = (int(150 + 90 * twinkle), int(135 + 85 * twinkle), int(95 + 105 * twinkle))
        pygame.draw.circle(scr, col, (sx, sy), radius)

    # Keep the heading until the letter has completed its reveal.
    header_fade = _v438_ease((elapsed - 5.00) / 0.48) if opening else 0.0
    header_alpha = int(255 * (1.0 - header_fade))
    title_font = make_font(30, bold=True)
    small_font = make_font(22, italic=True)
    prompt_font = make_font(18, bold=True)
    _v436_draw_centered_text(scr, "A LITTLE SURPRISE", (400, 295), title_font,
                             (248, 226, 170), header_alpha)
    _v436_draw_centered_text(scr, f"PREPARED ESPECIALLY FOR {name.upper()}", (400, 342),
                             small_font, (236, 220, 184), header_alpha)

    # Envelope shadow and body.
    shadow = pygame.Surface((560, 100), pygame.SRCALPHA)
    pygame.draw.ellipse(shadow, (0, 0, 0, 20), pygame.Rect(22, 22, 516, 58))
    pygame.draw.ellipse(shadow, (0, 0, 0, 36), pygame.Rect(52, 30, 456, 43))
    pygame.draw.ellipse(shadow, (0, 0, 0, 42), pygame.Rect(85, 34, 390, 34))
    scr.blit(shadow, (120, 710 + dy))

    left, top, right, bottom = 175, 475 + dy, 625, 755 + dy
    envelope_rect = pygame.Rect(left, top, right - left, bottom - top)
    pygame.draw.rect(scr, (12, 23, 55), envelope_rect, border_radius=8)
    for row in range(1, 26):
        y = top + row * 10
        mix = row / 26.0
        col = (int(14 + 5 * mix), int(28 + 13 * mix), int(64 + 19 * mix))
        pygame.draw.line(scr, col, (left + 4, y), (right - 4, y), 1)
    pygame.draw.rect(scr, (214, 178, 96), envelope_rect, 2, border_radius=8)
    pygame.draw.line(scr, (246, 222, 164), (left + 14, top + 4), (right - 14, top + 4), 1)

    # The upper flap opens completely before the letter begins to move.
    flap_progress = _v438_ease((elapsed - 0.28) / 1.38) if opening else 0.0
    flap_tip_y = int(round((top + 137) - 300 * flap_progress))
    pygame.draw.polygon(scr, (34, 55, 96),
                        [(left, top + 1), (right, top + 1), (400, flap_tip_y)])
    pygame.draw.polygon(scr, (214, 178, 96),
                        [(left, top + 1), (right, top + 1), (400, flap_tip_y)], 2)
    pygame.draw.line(scr, (246, 222, 164), (left + 8, top + 5),
                     (right - 8, top + 5), 1)

    # Letter movement starts only after the flap is fully open. It rises slowly,
    # from inside the envelope, and the front folds are drawn over it as a mask.
    letter_progress = _v438_ease((elapsed - 1.82) / 3.05) if opening else 0.0
    settle = math.sin(math.pi * letter_progress) * 5.0
    letter_top = 610.0 - 365.0 * letter_progress - settle + dy
    letter = pygame.Surface((320, 214), pygame.SRCALPHA)
    pygame.draw.rect(letter, (250, 245, 231), pygame.Rect(0, 0, 320, 214), border_radius=8)
    pygame.draw.rect(letter, (213, 178, 105), pygame.Rect(0, 0, 320, 214), 2, border_radius=8)
    pygame.draw.rect(letter, (232, 218, 186), pygame.Rect(11, 11, 298, 192), 1, border_radius=5)
    _v436_draw_centered_text(letter, "A WISH FOR YOU", (160, 64),
                             make_font(23, bold=True), (116, 83, 35))
    pygame.draw.line(letter, (196, 165, 112), (53, 107), (267, 107), 2)
    pygame.draw.line(letter, (218, 196, 156), (70, 132), (250, 132), 2)
    pygame.draw.line(letter, (218, 196, 156), (88, 155), (232, 155), 2)
    pygame.draw.circle(letter, (211, 176, 106), (160, 184), 4)

    # Hide the paper completely before the opening sequence; fade it in only
    # after the flap has cleared the envelope mouth.
    letter_alpha = int(255 * _v438_ease((elapsed - 1.68) / 0.42)) if opening else 0
    if letter_alpha > 0:
        tilt = (1.0 - letter_progress) * 2.2 - math.sin(math.pi * letter_progress) * 0.7
        rotated_letter = pygame.transform.rotozoom(letter, tilt, 1.0)
        rotated_letter.set_alpha(letter_alpha)
        # Only the part above the envelope mouth is visible. The rest of the
        # paper remains inside the envelope until it physically clears the edge.
        letter_layer = pygame.Surface((W, H), pygame.SRCALPHA)
        letter_layer.blit(rotated_letter,
                          rotated_letter.get_rect(center=(400, int(letter_top + 107))))
        visible_paper = pygame.Rect(left + 24, 0, (right - left) - 48, max(0, top - 2))
        if visible_paper.height > 0:
            scr.blit(letter_layer, (0, 0), visible_paper)

    # Front envelope folds sit in front of the paper, preventing it from
    # appearing to cut through or collide with the envelope edge.
    fold_color = (22, 40, 80)
    front_points = [(left, top + 100), (400, bottom - 20), (right, top + 100),
                    (right, bottom), (left, bottom)]
    pygame.draw.polygon(scr, fold_color, front_points)
    pygame.draw.polygon(scr, (214, 178, 96),
                        [(left, top + 100), (400, bottom - 20), (right, top + 100)], 2)
    pygame.draw.line(scr, (42, 64, 105), (left + 7, bottom - 7),
                     (right - 7, bottom - 7), 1)

    # The wax seal stays in place while closed, then releases and fades smoothly.
    seal_progress = _v438_ease((elapsed - 0.12) / 0.58) if opening else 0.0
    seal_alpha = int(255 * (1.0 - seal_progress))
    seal_scale = 1.0 + (0.12 * math.sin(math.pi * min(1.0, elapsed / 0.42))) if opening else 1.0
    seal_r = max(1, int(27 * seal_scale))
    seal = pygame.Surface((80, 80), pygame.SRCALPHA)
    pygame.draw.circle(seal, (155, 111, 43, seal_alpha), (40, 40), seal_r)
    pygame.draw.circle(seal, (250, 221, 151, seal_alpha), (40, 40), max(1, seal_r - 6), 3)
    pygame.draw.circle(seal, (255, 239, 197, seal_alpha), (40, 40), max(1, int(5 * seal_scale)))
    scr.blit(seal, (360, 574 + dy))

    # A few warm particles appear only while the letter is moving out.
    if opening and 2.0 < elapsed < 5.0:
        mote_strength = math.sin(math.pi * clamp((elapsed - 2.0) / 3.0))
        for i in range(14):
            angle = i * (math.tau / 14.0) + elapsed * 0.42
            radius = 108 + 18 * math.sin(elapsed * 1.7 + i)
            x = int(400 + math.cos(angle) * radius)
            y = int(470 + math.sin(angle) * (radius * 0.68) - letter_progress * 55)
            alpha = int(135 * mote_strength * (0.45 + 0.55 * math.sin(i * 1.7 + elapsed * 2.2) ** 2))
            if alpha > 8:
                pygame.draw.circle(scr, (245, 213, 145), (x, y), 2 if i % 3 else 3)

    if not opening:
        pulse = 0.72 + 0.28 * math.sin(game.t * 2.5)
        _v436_draw_centered_text(scr, "PRESS ENTER TO OPEN", (400, 865), prompt_font,
                                 (255, 226, 160), int(255 * pulse))
    elif elapsed < 1.45:
        prompt_alpha = int(255 * (1.0 - _v438_ease(elapsed / 1.45)))
        _v436_draw_centered_text(scr, "A LITTLE MOMENT, JUST FOR YOU", (400, 865),
                                 prompt_font, (255, 226, 160), prompt_alpha)
    elif elapsed > 4.35 and elapsed < 5.25:
        text_alpha = int(255 * _v438_ease((elapsed - 4.35) / 0.28) *
                         (1.0 - _v438_ease((elapsed - 4.90) / 0.30)))
        _v436_draw_centered_text(scr, "MADE WITH LOVE", (400, 865), prompt_font,
                                 (255, 226, 160), text_alpha)

    _v436_draw_centered_text(scr, "A MOMENT MADE JUST FOR YOU", (400, 915), small_font,
                             (190, 184, 166), 210)

    # Fade to the original title only after the letter has finished rising and settled.
    fade_to_title = _v438_ease((elapsed - 5.22) / 0.62) if opening else 0.0
    if fade_to_title > 0.0:
        fade = pygame.Surface((W, H), pygame.SRCALPHA)
        fade.fill((2, 4, 14, int(255 * fade_to_title)))
        scr.blit(fade, (0, 0))


# Initialize the new animation fields after the existing initializer has completed.
_v438_previous_game_init = Game.__init__

def _v438_game_init(self):
    _v438_previous_game_init(self)
    self._v438_envelope_elapsed = 0.0
    self._v438_title_fade = 1.0
    self._v438_title_transition = False

Game.__init__ = _v438_game_init


_v438_previous_reset = Game.reset

def _v438_reset(self, to="intro"):
    _v438_previous_reset(self, to)
    self._v438_envelope_elapsed = 0.0
    self._v438_title_fade = 1.0
    self._v438_title_transition = False

Game.reset = _v438_reset


# Start the longer staged animation only on the first ENTER press at the envelope screen.
_v438_previous_on_enter = Game.on_enter

def _v438_on_enter(self):
    was_opening = bool(getattr(self, "_v436_envelope_opening", False))
    _v438_previous_on_enter(self)
    if (getattr(self, "_v436_envelope_visible", False)
            and not was_opening
            and getattr(self, "_v436_envelope_opening", False)):
        self._v438_envelope_elapsed = 0.0
        self._v436_envelope_time = 0.0
        self._v438_title_transition = False

Game.on_enter = _v438_on_enter


# Keep the old update chain alive (including all sound/music updates), but prevent its
# 1.15-second envelope timeout from cutting this longer animation short.
_v438_previous_update = Game.update

def _v438_update(self, dt):
    opening_before_update = bool(getattr(self, "_v436_envelope_opening", False))
    if opening_before_update:
        self._v436_envelope_time = 0.0
    _v438_previous_update(self, dt)

    if opening_before_update and getattr(self, "_v436_envelope_visible", False):
        self._v438_envelope_elapsed += dt
        self._v436_envelope_time = 0.0
        if self._v438_envelope_elapsed >= 5.85:
            self._v436_envelope_opening = False
            self._v436_envelope_visible = False
            self._v436_envelope_time = 0.0
            self._v438_title_transition = True
            self._v438_title_fade = 0.0
            self.t = 0.0
            self.ts = 0.0
    elif getattr(self, "_v438_title_transition", False):
        self._v438_title_fade = min(1.0, self._v438_title_fade + dt / 0.90)
        if self._v438_title_fade >= 1.0:
            self._v438_title_transition = False

Game.update = _v438_update


# Replace only the envelope drawing; preserve the existing title and all other UI drawing.
_v438_previous_draw_ui = Game.draw_ui

def _v438_draw_ui(self):
    if getattr(self, "_v436_envelope_visible", False):
        _v438_draw_envelope(self)
        return
    _v438_previous_draw_ui(self)
    if getattr(self, "_v438_title_transition", False):
        overlay = pygame.Surface((W, H), pygame.SRCALPHA)
        alpha = int(255 * (1.0 - _v438_ease(self._v438_title_fade)))
        overlay.fill((2, 4, 14, alpha))
        self.screen.blit(overlay, (0, 0))

Game.draw_ui = _v438_draw_ui

# --------------------------------------------------------------------------------------
# V4.3.8 END
# --------------------------------------------------------------------------------------

# --------------------------------------------------------------------------------------
# V4.3.13 - ASPECT-SAFE FULLSCREEN / CINEMATIC BACKDROP / TOUCH SUPPORT
# The original 800x1200 design remains the logical canvas. It is always fitted
# proportionally; unused screen areas are filled with a subdued cosmic backdrop.
# This prevents stretching while avoiding plain black side bars.
# --------------------------------------------------------------------------------------
def _responsive_initial_window_size():
    """Choose a portrait window that fits comfortably on the current display."""
    try:
        sizes = pygame.display.get_desktop_sizes()
        desktop_w, desktop_h = sizes[0] if sizes else (800, 1200)
    except Exception:
        info = pygame.display.Info()
        desktop_w = max(360, int(getattr(info, "current_w", 800) or 800))
        desktop_h = max(480, int(getattr(info, "current_h", 1200) or 1200))

    # Leave room for the operating-system title bar and taskbar/dock.
    scale = min(0.84, (desktop_w * 0.90) / float(W),
                (desktop_h * 0.86) / float(H))
    scale = max(0.25, scale)
    return max(280, int(W * scale)), max(420, int(H * scale))


def _responsive_get_backdrop(self, size):
    """Create a soft, dark cosmic backdrop to fill unused screen space."""
    cache = getattr(self, "_responsive_backdrop_cache", None)
    if cache is None:
        cache = {}
        self._responsive_backdrop_cache = cache
    if size in cache:
        return cache[size]

    dw, dh = size
    source = getattr(self, "bg", None)
    if source is None or dw <= 0 or dh <= 0:
        return None

    # Downsample first, then enlarge: this creates a soft atmospheric extension
    # of the game's own starry background without stretching the actual artwork.
    soft_w = max(48, dw // 12)
    soft_h = max(48, dh // 12)
    soft = pygame.transform.smoothscale(source, (soft_w, soft_h))
    backdrop = pygame.transform.smoothscale(soft, (dw, dh))

    # Keep the side backdrop subdued so the original portrait composition remains
    # the visual focus and text outside the game canvas is never duplicated.
    backdrop.fill((150, 160, 195), special_flags=pygame.BLEND_RGB_MULT)
    cache.clear()  # retain only the current display size to avoid excess memory use
    cache[size] = backdrop
    return backdrop


def _responsive_present(self):
    """Present the original portrait canvas without distorting its proportions."""
    target = pygame.display.get_surface()
    if target is None:
        return
    self.display_surface = target
    dw, dh = target.get_size()
    if dw <= 0 or dh <= 0:
        return

    # Fill the physical display with a subdued version of the game's own cosmic
    # background. The foreground game canvas is then drawn sharply and proportionally.
    if getattr(self, "_responsive_show_backdrop", True):
        backdrop = _responsive_get_backdrop(self, (dw, dh))
        if backdrop is not None:
            target.blit(backdrop, (0, 0))
        else:
            target.fill((3, 5, 17))
    else:
        target.fill((3, 5, 17))

    # FIT is always used for the actual game artwork. This prevents the envelope,
    # birthday text, cake and characters from becoming wide, short or squashed.
    scale = min(dw / float(W), dh / float(H))
    out_w = max(1, int(round(W * scale)))
    out_h = max(1, int(round(H * scale)))
    x = (dw - out_w) // 2
    y = (dh - out_h) // 2
    if (out_w, out_h) == (W, H):
        target.blit(self.screen, (x, y))
    else:
        frame = pygame.transform.smoothscale(self.screen, (out_w, out_h))
        target.blit(frame, (x, y))
    pygame.display.flip()


def _responsive_toggle_fullscreen(self):
    """Toggle fullscreen while remembering the user's last window size."""
    try:
        if not getattr(self, "_responsive_fullscreen", False):
            current = pygame.display.get_surface()
            if current is not None:
                size = current.get_size()
                if size[0] > 0 and size[1] > 0:
                    self._responsive_windowed_size = size
            info = pygame.display.Info()
            full_size = (max(1, int(info.current_w)), max(1, int(info.current_h)))
            self.display_surface = pygame.display.set_mode(full_size, pygame.FULLSCREEN)
            self._responsive_fullscreen = True
        else:
            self.display_surface = pygame.display.set_mode(
                self._responsive_windowed_size, pygame.RESIZABLE
            )
            self._responsive_fullscreen = False
    except pygame.error:
        # Keep the current display intact if the platform rejects a mode switch.
        self._responsive_fullscreen = bool(getattr(self, "_responsive_fullscreen", False))


def _responsive_run(self):
    """Main loop with resizable display, fullscreen toggle and phone touch controls."""
    finger_down = getattr(pygame, "FINGERDOWN", -1001)
    finger_up = getattr(pygame, "FINGERUP", -1002)
    window_size_changed = getattr(pygame, "WINDOWSIZECHANGED", -1003)
    window_focus_lost = getattr(pygame, "WINDOWFOCUSLOST", -1004)

    while True:
        dt = min(self.clock.tick(FPS) / 1000.0, 0.05)
        for e in pygame.event.get():
            if e.type == pygame.QUIT:
                self._responsive_touch_space = False
                return

            if e.type == pygame.KEYDOWN:
                if e.key == pygame.K_ESCAPE:
                    self._responsive_touch_space = False
                    return
                elif e.key == pygame.K_f:
                    _responsive_toggle_fullscreen(self)
                elif e.key == pygame.K_v:
                    # Optional: turn the soft cinematic background around the canvas on/off.
                    self._responsive_show_backdrop = not getattr(self, "_responsive_show_backdrop", True)
                elif e.key == pygame.K_m:
                    audio = getattr(self, "audio", None)
                    if audio is not None:
                        audio.play("chime")
                elif e.key == pygame.K_r:
                    self._responsive_touch_space = False
                    self.reset("intro")
                elif e.key in (pygame.K_RETURN, pygame.K_KP_ENTER):
                    self.on_enter()

            elif e.type == finger_down:
                # On a phone: tap to advance/open; hold during the candle scene to blow.
                if self.state == "blow":
                    self._responsive_touch_space = True
                else:
                    self.on_enter()

            elif e.type == finger_up:
                self._responsive_touch_space = False

            elif e.type == pygame.MOUSEBUTTONDOWN and getattr(e, "button", 1) == 1:
                # Ignore synthetic mouse events generated from a real touchscreen.
                if not getattr(e, "touch", False):
                    if self.state == "blow":
                        self._responsive_touch_space = True
                    else:
                        self.on_enter()

            elif e.type == pygame.MOUSEBUTTONUP and getattr(e, "button", 1) == 1:
                if not getattr(e, "touch", False):
                    self._responsive_touch_space = False

            elif e.type == window_focus_lost:
                self._responsive_touch_space = False

            elif e.type in (pygame.VIDEORESIZE, window_size_changed):
                # Pygame updates the window surface for RESIZABLE windows. Read it again
                # on the next present so minimizing/restoring and resizing are handled.
                surface = pygame.display.get_surface()
                if surface is not None and not getattr(self, "_responsive_fullscreen", False):
                    size = surface.get_size()
                    if size[0] > 0 and size[1] > 0:
                        self._responsive_windowed_size = size

        self.update(dt)
        self.draw()
        _responsive_present(self)


Game.run = _responsive_run

# --------------------------------------------------------------------------------------
# V4.3.13 END
# --------------------------------------------------------------------------------------

# Run only after every animation override and wrapper has been installed.
if __name__ == "__main__":
    main()
