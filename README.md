async function preprocessForOcr(dataUrl) {
    return new Promise((resolve) => {
        const img = new Image();
        img.onload = () => {
            const canvas = document.createElement('canvas');
            const scale = Math.max(1, 1600 / Math.max(img.width, img.height));
            canvas.width = Math.round(img.width * scale);
            canvas.height = Math.round(img.height * scale);
            const ctx = canvas.getContext('2d');
            ctx.filter = 'grayscale(100%) contrast(180%) brightness(110%)';
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            resolve(canvas.toDataURL('image/png'));
        };
        img.onerror = () => resolve(dataUrl);
        img.src = dataUrl;
    });
}

function cleanSerialCandidate(raw) {
    if (!raw) return '';
    const cleaned = String(raw)
        .replace(/^(?:S\s*\/?\s*N|SN|SERIAL(?:\s+NUMBER)?|N[º°]?\s*(?:DE\s*)?S[ÉE]RIE)\s*[:\-]?\s*/i, '')
        .split(/MADE IN|MODELO|MODEL|PN|P\/N|\n/i)[0]
        .trim()
        .replace(/\s{2,}/g, ' ');
    // Rejeita leituras típicas de ruído sem dígitos ou muito curtas
    if (cleaned.length < 6 || !/\d/.test(cleaned)) return '';
    return cleaned;
}

async function detectSerialFromPhotos() {
    if (!tempPhotos.length) {
        showDetectStatus('Envie pelo menos uma foto da etiqueta primeiro.', 'warn');
        return;
    }
    const serialInput = document.getElementById('serialNumber');
    const apiKey = (state.store.geminiApiKey || '').trim();

    if (apiKey) {
        showDetectStatus('Analisando etiqueta com IA (Gemini)...', 'info');
        for (const photo of tempPhotos) {
            try {
                const found = cleanSerialCandidate(await detectSerialWithGemini(photo, apiKey));
                if (found) {
                    serialInput.value = found;
                    showDetectStatus(`S/N identificado pela IA: ${found}`, 'success');
                    return;
                }
            } catch (err) {
                console.error('Erro Gemini:', err);
                showDetectStatus('Falha na API do Gemini. Tentando OCR com alto contraste...', 'warn');
            }
        }
    } else {
        showDetectStatus('Sem chave do Gemini: usando OCR local (menos preciso em placas).', 'warn');
    }

    if (typeof Tesseract === 'undefined') {
        showDetectStatus('Configure a chave do Gemini em Configurações & Loja para ler etiquetas.', 'warn');
        return;
    }

    for (const photo of tempPhotos) {
        try {
            const highContrast = await preprocessForOcr(photo);
            const { data: { text } } = await Tesseract.recognize(highContrast, 'eng');
            const match = text.match(/(?:S\s*\/?\s*N|SN|SERIAL)\s*[:\-]?\s*([A-Z0-9][A-Z0-9\-\s]{5,32})/i);
            const candidate = cleanSerialCandidate(match?.[1]);
            if (candidate) {
                serialInput.value = candidate;
                showDetectStatus(`S/N encontrado (OCR): ${candidate}`, 'success');
                return;
            }
        } catch (e) {
            console.error('Erro Tesseract:', e);
        }
    }

    showDetectStatus('Leitura automática imprecisa. Confira/digite o S/N ou cole a chave do Gemini.', 'warn');
}
