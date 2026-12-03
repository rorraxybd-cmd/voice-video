import os
import io
import csv
import shutil
import zipfile
from pathlib import Path
from concurrent.futures import ProcessPoolExecutor
from PIL import Image, ImageFilter, ImageOps, ImageEnhance

# ==============================================================================
# rorraxy - Ultra-Fast 2K HQ (1440x2560) 9:16 Reels WebP & Brand SEO Processor
# ==============================================================================

CATEGORIES_SEO = {
    "1":  ("watches", "WATCHES", "rorraxy-watches-luxury-timepiece", "rorraxy, watches, luxury watch, handcrafted timepiece, rorraxy retail"),
    "2":  ("jewelry", "JEWELRY", "rorraxy-jewelry-handcrafted-luxury", "rorraxy, jewelry, luxury jewelry, handcrafted ornaments, rorraxy retail"),
    "3":  ("bracelets", "BRACELETS", "rorraxy-bracelets-artisan-fashion", "rorraxy, bracelets, artisan bracelet, wristwear, rorraxy retail"),
    "4":  ("clocks", "CLOCKS", "rorraxy-clocks-wall-desk-decor", "rorraxy, clocks, luxury wall clock, desk clock, rorraxy retail"),
    "5":  ("lamps-lighting", "LAMPS & LIGHTING", "rorraxy-lamps-lighting-ambient-decor", "rorraxy, lamps and lighting, ambient home light, decor lamp, rorraxy retail"),
    "6":  ("wall-art-decor", "WALL ART & DECOR", "rorraxy-wall-art-decor-home-luxury", "rorraxy, wall art and decor, home wall decor, luxury art, rorraxy retail"),
    "7":  ("luxury-gifts", "LUXURY GIFTS", "rorraxy-luxury-gifts-exclusive-collection", "rorraxy, luxury gifts, exclusive gift box, premium gifts, rorraxy retail"),
    "8":  ("accessories", "ACCESSORIES", "rorraxy-accessories-lifestyle-essentials", "rorraxy, accessories, fashion accessories, lifestyle essentials, rorraxy retail"),
    "9":  ("cloth", "CLOTH", "rorraxy-cloth-apparel-fashion-wear", "rorraxy, cloth, luxury apparel, fashion wear, rorraxy retail"),
    "10": ("sports", "SPORTS", "rorraxy-sports-gear-active-lifestyle", "rorraxy, sports, sports accessories, active gear, rorraxy retail"),
    "11": ("pottery-clay", "POTTERY & CLAY", "rorraxy-pottery-clay-handcrafted-art", "rorraxy, pottery and clay, clay craft, ceramic decor, rorraxy retail"),
    "12": ("shoes", "SHOES", "rorraxy-shoes-footwear-style-collection", "rorraxy, shoes, luxury footwear, modern shoes, rorraxy retail"),
}

# 2K High-Resolution 9:16 Canvas (1440 x 2560) — সর্বোচ্চ কোয়ালিটির জন্য
TARGET_WIDTH = 1440
TARGET_HEIGHT = 2560
WEBP_QUALITY = 92  # ক্রিস্টাল ক্লিয়ার কোয়ালিটি (একবিন্দুও ফাটবে না)

def convert_to_hq_reels_9_16(img: Image.Image, mode: str = "fit_blur") -> Image.Image:
    """
    2:3 বা যেকোনো ছবিকে সর্বোচ্চ কোয়ালিটিতে 1440x2560 (9:16) ফ্রেমে রূপান্তর করে।
    """
    img = ImageOps.exif_transpose(img).convert("RGB")
    
    if mode == "crop":
        canvas = ImageOps.fit(
            img,
            (TARGET_WIDTH, TARGET_HEIGHT),
            method=Image.Resampling.LANCZOS,
            centering=(0.5, 0.5)
        )
    else:
        # ১. আল্ট্রা-ফাস্ট ডার্ক ব্লার ব্যাকগ্রাউন্ড
        small_bg = ImageOps.fit(img, (216, 384), method=Image.Resampling.BILINEAR)
        small_bg = small_bg.filter(ImageFilter.GaussianBlur(radius=10))
        bg = small_bg.resize((TARGET_WIDTH, TARGET_HEIGHT), Image.Resampling.BILINEAR)
        dark_overlay = Image.new("RGB", (TARGET_WIDTH, TARGET_HEIGHT), (0, 0, 0))
        bg = Image.blend(bg, dark_overlay, alpha=0.45)
        
        # ২. মূল 2:3 ছবি সর্বোচ্চ Lanczos রেজোলিউশনে বসানো (কোনো অংশ না কেটে)
        fg = img.copy()
        fg.thumbnail((TARGET_WIDTH, TARGET_HEIGHT), Image.Resampling.LANCZOS)
        paste_x = (TARGET_WIDTH - fg.width) // 2
        paste_y = (TARGET_HEIGHT - fg.height) // 2
        bg.paste(fg, (paste_x, paste_y))
        canvas = bg

    canvas = ImageEnhance.Sharpness(canvas).enhance(1.06)
    return canvas

def build_seo_exif(title: str, description: str, keywords: str) -> bytes:
    """WebP ফাইলের ভেতরে rorraxy ব্র্যান্ড ও ক্যাটাগরির পূর্ণাঙ্গ SEO মেটাডেটা এম্বেড করে"""
    exif = Image.Exif()
    exif[0x010E] = description                    # ImageDescription
    exif[0x013B] = "rorraxy"                      # Artist / Brand
    exif[0x8298] = "Copyright rorraxy"            # Copyright
    exif[0x9C9B] = title.encode("utf-16le")       # XPTitle
    exif[0x9C9C] = description.encode("utf-16le") # XPComment
    exif[0x9C9E] = keywords.encode("utf-16le")    # XPKeywords
    exif[0x9C9F] = "rorraxy".encode("utf-16le")   # XPAuthor
    return exif.tobytes()

def _worker_process_image(task):
    """আলাদা CPU কোরে সমান্তরালে একটি ছবি প্রসেস করার ফাংশন"""
    idx, fpath_str, out_dir_str, fit_mode, cat_key, cat_title, seo_slug, seo_keywords = task
    fpath = Path(fpath_str)
    out_path = Path(out_dir_str)
    try:
        with Image.open(fpath) as img:
            hq_reels = convert_to_hq_reels_9_16(img, mode=fit_mode)
            out_name = f"{seo_slug}-{idx:02d}.webp"
            out_file = out_path / out_name
            
            seo_title = f"rorraxy {cat_title.title()} Collection #{idx:02d}"
            alt_text = f"rorraxy {cat_title.lower()} high resolution 9:16 reels showcase"
            exif_bytes = build_seo_exif(seo_title, alt_text, seo_keywords)

            hq_reels.save(
                out_file,
                format="WEBP",
                quality=WEBP_QUALITY,
                method=3,  # method=3 দিলে কোয়ালিটি ৯২-এ অক্ষুণ্ণ রেখে সর্বোচ্চ স্পিডে সেভ হয়
                exif=exif_bytes
            )
            return (
                idx,
                str(out_file),
                fpath.name,
                out_name,
                [out_name, "rorraxy", cat_key, f"{TARGET_WIDTH}x{TARGET_HEIGHT}", "WEBP", seo_title, alt_text, seo_keywords],
                None
            )
    except Exception as e:
        return (idx, None, fpath.name, None, None, str(e))

def run_rorraxy_reels_pipeline(
    preset_category: str = "",
    preset_mode: str = "1",
    input_dir: str = "input_photos",
    output_dir: str = "rorraxy_output"
):
    print("=" * 60)
    print("  rorraxy - 2K HQ (1440x2560) 9:16 WebP & SEO Processor")
    print("=" * 60)
    for k, v in CATEGORIES_SEO.items():
        print(f"  [{k:>2}] {v[1]}")
    print("=" * 60)

    cat_choice = str(preset_category).strip()
    if cat_choice not in CATEGORIES_SEO:
        cat_choice = input("ক্যাটাগরি নম্বর দিন (1-12) এবং Enter চাপুন: ").strip()
    if cat_choice not in CATEGORIES_SEO:
        print("[!] ভুল নম্বর দিয়েছেন। ডিফল্ট হিসেবে '1' (WATCHES) নেওয়া হলো।")
        cat_choice = "1"

    mode_choice = str(preset_mode).strip()
    if mode_choice not in ("1", "2"):
        mode_choice = input("ফ্রেম মোড দিন [1 = Full Fit Blur, 2 = Full Crop]: ").strip()
    fit_mode = "crop" if mode_choice == "2" else "fit_blur"

    cat_key, cat_title, seo_slug, seo_keywords = CATEGORIES_SEO[cat_choice]
    print(f"\nনির্বাচিত ক্যাটাগরি: {cat_title} | ফ্রেম মোড: {'Full Crop' if fit_mode == 'crop' else 'Full Fit Blur'}")

    in_colab = False
    try:
        import google.colab
        from google.colab import files as colab_files
        in_colab = True
    except ImportError:
        in_colab = False

    in_path = Path(input_dir)
    out_path = Path(output_dir)

    # পুরনো রান থেকে জমে থাকা ফাইল পরিষ্কার করা যাতে নতুন ব্যাচে পুরনো ছবি না মেশে
    if in_colab and in_path.exists():
        shutil.rmtree(in_path, ignore_errors=True)
    if out_path.exists():
        shutil.rmtree(out_path, ignore_errors=True)

    in_path.mkdir(parents=True, exist_ok=True)
    out_path.mkdir(parents=True, exist_ok=True)

    if in_colab:
        print("\nনিচের 'Choose Files' বাটনে ক্লিক করে আপনার ২০-২৫টি ছবি সিলেক্ট করুন:")
        uploaded = colab_files.upload()
        if not uploaded:
            print("[!] কোনো ফাইল আপলোড করা হয়নি।")
            return
        for fname, content in uploaded.items():
            (in_path / fname).write_bytes(content)

    valid_exts = {".jpg", ".jpeg", ".png", ".webp", ".bmp", ".tiff"}
    files = sorted([f for f in in_path.iterdir() if f.is_file() and f.suffix.lower() in valid_exts])

    if not files:
        print(f"\n[!] '{input_dir}' ফোল্ডারে কোনো ছবি পাওয়া যায়নি!")
        return

    zip_path = out_path / f"rorraxy-{cat_key}-9x16-hq-seo.zip"
    csv_path = out_path / f"rorraxy-{cat_key}-seo-data.csv"

    processed_files = []
    csv_rows = [["File Name", "Brand", "Category", "Resolution", "Format", "SEO Title", "Alt Text", "Search Keywords"]]

    tasks = [
        (idx, str(fpath), str(out_path), fit_mode, cat_key, cat_title, seo_slug, seo_keywords)
        for idx, fpath in enumerate(files, start=1)
    ]

    print(f"\nমোট {len(files)}টি ছবি 2K রেজোলিউশনে (1440x2560) প্রসেস হচ্ছে...")

    # মাল্টি-কোর CPU প্রসেসিং (সবগুলো ছবি একসাথে প্রসেস হবে)
    with ProcessPoolExecutor(max_workers=os.cpu_count() or 2) as executor:
        results = list(executor.map(_worker_process_image, tasks))

    for idx, out_file_str, orig_name, out_name, csv_row, err in sorted(results, key=lambda x: x[0]):
        if err is None and out_file_str:
            processed_files.append(Path(out_file_str))
            csv_rows.append(csv_row)
            print(f"  [✓] ({idx}/{len(files)}) {orig_name} -> {out_name}")
        else:
            print(f"  [✗] {orig_name} স্কিপ করা হয়েছে (কারণ: {err})")

    with open(csv_path, mode="w", newline="", encoding="utf-8") as cf:
        writer = csv.writer(cf)
        writer.writerows(csv_rows)

    # WebP আগে থেকেই কম্প্রেসড তাই ZIP_STORED দিলে আরও দ্রুত ZIP তৈরি হয়
    with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_STORED) as zf:
        for pf in processed_files:
            zf.write(pf, arcname=pf.name)
        zf.write(csv_path, arcname=csv_path.name)

    print("\n" + "=" * 60)
    print(f"সম্পন্ন! মোট {len(processed_files)}টি 2K হাই-রেজোলিউশন WebP ছবি তৈরি হয়েছে।")
    print(f"ZIP ফাইল: {zip_path.resolve()}")
    print("=" * 60)

    if in_colab:
        print("অটোমেটিক ZIP ডাউনলোড শুরু হচ্ছে...")
        colab_files.download(str(zip_path))

if __name__ == "__main__":
    # টিপস: নিচের "" এর ভেতরে ক্যাটাগরি নম্বর (যেমন "1") লিখে দিলে আর ইনপুট চাইবে না, সরাসরি আপলোড বাটন আসবে!
    # ফ্রেম মোড: "1" = ছবি না কেটে ডার্ক ব্লার ব্যাকগ্রাউন্ড, "2" = পুরো স্ক্রিন ক্রপ
    run_rorraxy_reels_pipeline(preset_category="", preset_mode="1")
