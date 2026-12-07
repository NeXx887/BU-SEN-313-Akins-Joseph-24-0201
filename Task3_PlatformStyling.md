3. Platform styling (iOS & Android shadows)
Question:
Style a card or button with drop shadows that work properly across both iOS and Android using platform-specific styling in React Native.
Answer:
// PlatformCard.tsx
import { Platform, StyleSheet, Text, View } from 'react-native';

export default function PlatformCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Platform Shadow Card</Text>
      <Text style={styles.subtitle}>
        Styled for {Platform.OS === 'ios' ? 'iOS' : 'Android'}
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#ffffff',
    borderRadius: 12,
    padding: 16,
    margin: 16,
    ...Platform.select({
      ios: {
        shadowColor: '#000000',
        shadowOffset: { width: 0, height: 4 },
        shadowOpacity: 0.15,
        shadowRadius: 8,
      },
      android: {
        elevation: 6,
      },
    }),
  },
  title: {
    fontSize: 16,
    fontWeight: '700',
    color: '#111827',
  },
  subtitle: {
    marginTop: 4,
    fontSize: 13,
    color: '#6b7280',
  },
});

