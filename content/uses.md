+++
title = "Uses"
description = "The System Manifest: Hardware, software, and analog backup systems"
+++

# The System Manifest

A syntax-highlighted specification of the tools, hardware, and analog systems that power my daily workflow.

---

<div class="code-block">

## [CORE_INFRASTRUCTURE]

{{ manifest_item(key="laptop_primary", value="ThinkPad X1 Carbon Gen 9", comment="Intel i7-1185G7, 16GB RAM. Because real engineers use ThinkPads.") }}
{{ manifest_item(key="os_distro", value="Pop!_OS 22.04 LTS", comment="Because I need drivers that actually work, and I'm too lazy for Arch.") }}
{{ manifest_item(key="kernel_version", value="5.19.x (rolling)", comment="Living on the bleeding edge, one kernel panic at a time.") }}
{{ manifest_item(key="display_primary", value="Dell UltraSharp U2720Q 27-inch 4K", comment="60Hz is fine when you're pushing pixels, not frames.") }}
{{ manifest_item(key="display_secondary", value="Random 1080p monitor from the garage", comment="For Stack Overflow and terminal windows. It doesn't need to be pretty.") }}
{{ manifest_item(key="desk_setup", value="Autonomous SmartDesk Pro (standing)", comment="Pretending I actually stand while coding.") }}

## [INTERFACE_LAYER]

{{ manifest_item(key="keyboard_mech", value="Keychron K8 Pro (Brown switches)", comment="QMK firmware. Because I *need* to remap Caps Lock to Escape.") }}
{{ manifest_item(key="mouse_primary", value="Logitech MX Master 3", comment="The horizontal scroll wheel is criminally underrated.") }}
{{ manifest_item(key="audio_headphones", value="Sony WH-1000XM4", comment="For when coworkers won't stop talking about their weekend.") }}
{{ manifest_item(key="audio_speakers", value="Audioengine A2+ (Walnut)", comment="Overkill for Spotify, perfect for late-night coding sessions.") }}
{{ manifest_item(key="microphone", value="Blue Yeti (Blackout Edition)", comment="Overkill for Zoom calls, perfect for podcasts I'll never make.") }}
{{ manifest_item(key="webcam", value="Logitech C920 HD Pro", comment="Still better than any laptop webcam in 2024.") }}

## [DEV_RUNTIME]

{{ manifest_item(key="editor_primary", value="Neovim (0.9.x)", comment="Yes, I know how to exit. Sometimes. On the first try. Maybe.") }}
{{ manifest_item(key="editor_secondary", value="VS Code (Insiders)", comment="For when I need actual debugging tools and IntelliSense that doesn't hate me.") }}
{{ manifest_item(key="terminal_emulator", value="Alacritty", comment="GPU-accelerated terminal. Because rendering text is *clearly* a bottleneck.") }}
{{ manifest_item(key="shell", value="zsh + oh-my-zsh", comment="With 47 plugins that add 3 seconds to my shell startup time. Worth it.") }}
{{ manifest_item(key="version_control", value="git + lazygit", comment="I use the CLI. Except when I don't. Then I use lazygit.") }}
{{ manifest_item(key="container_runtime", value="Docker + docker-compose", comment="It works on my machine. Now it works on yours too.") }}
{{ manifest_item(key="language_runtimes", value="Python 3.14, Rust 1.75, Node 20.x, Go 1.21", comment="Collecting language runtimes like Pokémon cards.") }}
{{ manifest_item(key="package_managers", value="uv (Python), cargo (Rust), pnpm (Node)", comment="Because npm is slow and I have Opinions™.") }}
{{ manifest_item(key="database_local", value="PostgreSQL 15 + pgAdmin 4", comment="Relational databases: still solving problems since 1974.") }}
{{ manifest_item(key="api_testing", value="Bruno", comment="Open-source Postman alternative. Git-friendly API collections.") }}
{{ manifest_item(key="browser_dev", value="Firefox Developer Edition", comment="Better dev tools, worse Chrome compatibility. The eternal tradeoff.") }}

## [ANALOG_BACKUP]

{{ manifest_item(key="notebook_primary", value="Leuchtturm1917 A5 (Dotted)", comment="For system diagrams that will never be digitized.") }}
{{ manifest_item(key="pen_favorite", value="Pilot G2 0.7mm (Black)", comment="The only correct pen. Fight me.") }}
{{ manifest_item(key="coffee_method", value="AeroPress (Inverted)", comment="Pretentious? Maybe. Delicious? Absolutely. Fast? You bet.") }}
{{ manifest_item(key="coffee_beans", value="Local roaster (rotating single-origins)", comment="Light roast supremacy. Dark roast is just burnt beans.") }}
{{ manifest_item(key="desk_beverage", value="Hydroflask 32oz (always water)", comment="Stay hydrated, kids. Your kidneys will thank you.") }}
{{ manifest_item(key="reading_current", value="The Pragmatic Programmer (20th Anniversary Edition)", comment="Re-read #4. Still finding new things every time.") }}
{{ manifest_item(key="whiteboard", value="Full wall-mounted (8ft × 4ft)", comment="For architectural diagrams that never get photographed before being erased.") }}
{{ manifest_item(key="plant_desk", value="Snake Plant (Sansevieria)", comment="The only plant that survives my care schedule: none.") }}

</div>

---

**Last updated**: December 2024
**Config version**: 2.1.0
**Stability**: Mostly stable, occasional dependency conflicts
