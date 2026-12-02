rorraxy শর্টস ও রিলস মাস্টার নোট

১. ফরম্যাট ও সাইজ

অনুপাত: 9:16

রেজোলিউশন: 1080x1920 (বা দ্রুত/হালকা কাজের জন্য 720x1280)

ফ্রেম রেট: 24 FPS

ফাইলের সাইজ নিয়ন্ত্রণ: crf = 23 এবং অডিও বিটরেট 128k

দৈর্ঘ্য: 15s / 30s / 45s / সর্বোচ্চ 60s

২. ভিজ্যুয়াল, হুক ও মোশন

শুরু: প্রথম ১ সেকেন্ডে শক্ত ভিজ্যুয়াল হুক

ট্রানজিশন: 0.45s স্মুথ ক্রস-ফেড এবং নিয়মিত জুম/প্যান প্যাটার্ন ইন্টারাপ্ট

ব্যাকগ্রাউন্ড ও কনট্রাস্ট: প্রয়োজন অনুযায়ী ব্যাকগ্রাউন্ড রিমুভ ON/OFF, কালো বা সাদা ব্যাকগ্রাউন্ডে প্রোডাক্টের পরিষ্কার কনট্রাস্ট এবং সেফ জোন রক্ষা

ক্যাপশন ও ওভারলে: ক্লিন লুকের জন্য OFF, প্রয়োজনে ছোট ও স্পষ্ট ক্যাপশন/হাইলাইট

৩. অডিও লেয়ার (কোনো যান্ত্রিক শব্দ ছাড়া)

ভয়েস: থাকলে যুক্ত হবে (স্বাভাবিক গতি ও পজসহ), না থাকলে OFF

মিউজিক: কপিরাইট-মুক্ত হালকা মিউজিক; ভয়েস চলাকালীন অটো-ডাকিংয়ে ভলিউম কমে যাবে

ব্যাকগ্রাউন্ড সাউন্ড: মানানসই ন্যাচারাল পরিবেশ/মুড সাউন্ড

অডিও ইফেক্ট (SFX): নির্দিষ্ট দৃশ্যে পরিষ্কার ও কপিরাইট-মুক্ত SFX

কৃত্রিম হামিং বা রোবোটিক শব্দ: সম্পূর্ণ নিষিদ্ধ

৪. কাজের সময় যে ৪টি ছোট নোট আলাদা রাখবেন

হুক ও দৈর্ঘ্য নোট: কোন দৈর্ঘ্য (15s–60s) এবং শুরুর হুক কী

ছবি ও কনট্রাস্ট নোট: কোন ছবিতে ব্যাকগ্রাউন্ড রিমুভ বা কালো/সাদা ব্যাকগ্রাউন্ড থাকবে

অডিও নোট: ভয়েস, কপিরাইট-মুক্ত মিউজিক, ব্যাকগ্রাউন্ড সাউন্ড ও SFX-এর তালিকা

আউটপুট নোট: চূড়ান্ত সেকেন্ড, ফাইলের MB এবং কোন ভার্সনটি সেভ হয়েছে

৫. ভিডিওর ভেতরের অটোমেটিক এসইও (মেটাডাটা ও ফাইলের নাম)

ভিডিও ফাইল তৈরি করার সময় নিচের তথ্যগুলো দিলে ফাইলের নাম ও ভেতরের মেটাডাটা (title, artist, genre, comment) স্বয়ংক্রিয়ভাবে গুছিয়ে নেওয়া যাবে। সোশ্যাল মিডিয়া বা ওয়েবসাইটে আপলোডের সময় সেখানকার টাইটেল, ডেসক্রিপশন ও হ্যাশট্যাগ আলাদাভাবে সেট করবেন।

যে তথ্যগুলো দেবেন

কোম্পানির / ব্র্যান্ডের নাম: rorraxy

মোড / প্ল্যাটফর্ম: wholesale অথবা retail

ক্যাটাগরি (index পেজ অনুযায়ী):

watches (WATCHES)

jewelry (JEWELRY)

bracelets (BRACELETS)

clocks (CLOCKS)

lamps-lighting (LAMPS & LIGHTING)

wall-art-decor (WALL ART & DECOR)

luxury-gifts (LUXURY GIFTS)

accessories (ACCESSORIES)

cloth (CLOTH)

sports (SPORTS)

pottery-clay (POTTERY & CLAY)

shoes (SHOES)

প্রোডাক্ট বা মূল বিষয়: যেমন brass-watch-lot বা artisan-carved-lamps

সংক্ষিপ্ত বিবরণ / কি-ওয়ার্ড: যেমন Factory direct wholesale lot with custom branding

অটোমেটিক নাম ও মেটাডাটা তৈরি করার হেল্পার কোড

import re

def build_video_seo(brand="rorraxy", mode="wholesale", category="watches", product="product-reel", description=""):
    def clean_slug(val):
        s = re.sub(r"[^a-zA-Z0-9]+", "-", str(val or "").strip().lower()).strip("-")
        return s or "item"

    b_slug = clean_slug(brand)
    m_slug = clean_slug(mode)
    c_slug = clean_slug(category)
    p_slug = clean_slug(product)

    filename = f"{b_slug}-{c_slug}-{p_slug}-{m_slug}.mp4"
    title_tag = f"{brand} | {category} | {product}".strip(" |")
    desc_tag = description.strip() or f"{brand} {mode} {category} showcase - {product}"

    metadata_args = [
        "-metadata", f"title={title_tag}",
        "-metadata", f"artist={brand}",
        "-metadata", f"genre={category}",
        "-metadata", f"comment={desc_tag}",
    ]
    return filename, metadata_args
