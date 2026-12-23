# PassioNutritionAISDK 

## Version 3.4.0

```Swift
import AVFoundation
import Accelerate
import CommonCrypto
import CoreML
import CoreMedia
import CoreMotion
import CryptoKit
import DeveloperToolsSupport
import Foundation
import MLCompute
import Metal
import MetalPerformanceShaders
import SQLite3
import SwiftUI
import UIKit
import VideoToolbox
import Vision
import simd

@MainActor @objc @preconcurrency public class AVCaptureViedeoPreviewView : UIView {

    @MainActor @preconcurrency override dynamic public func layoutSubviews()

    @objc deinit
}

/// Returning all information of Amount estimation and directions how to move the device for better estimation
public protocol AmountEstimate {

    /// Scanned Volume estimate in ml
    var volumeEstimate: Double? { get }

    /// Scanned Amount in grams
    var weightEstimate: Double? { get }

    /// The quality of the estimate (eventually for feedback to the user or SDK-based app developer)
    var estimationQuality: PassioNutritionAISDK.EstimationQuality? { get }

    /// Hints how to move the device for better estimation.
    var moveDevice: PassioNutritionAISDK.MoveDirection? { get }

    /// The Angel in radians from the perpendicular surface.
    var viewingAngle: Double? { get }
}

public struct ArchitectureStructure : Codable {

    public let modelName: String?

    public let modelId: String?

    public let datasetId: String?

    public let trainingRunId: String?

    public let filename: PassioNutritionAISDK.FileName?

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// Barcode (typealias String) is the string representation of the barcode id
public typealias Barcode = String

/// The BarcodeCandidate protocol returns the barcode candidate.
public protocol BarcodeCandidate {

    /// Passio ID recognized by the model
    var value: String { get }

    /// boundingBox CGRect representing the predicted bounding box in normalized coordinates.
    var boundingBox: CGRect { get }
}

/// Implement the BarcodeDetectionDelegate protocol to receive delegate methods from the object detection. Barcode detection is optional and initiated when starting Object Detection or Classification.
public protocol BarcodeDetectionDelegate : AnyObject {

    /// Called when a barcode is detected.
    /// - Parameter barcodes: Array of BarcodeCandidate
    func barcodeResult(barcodes: [any PassioNutritionAISDK.BarcodeCandidate])
}

/// Implement the BarcodeRecognitionDelegate protocol to receive delegate method from the startBarcodeScanning
public protocol BarcodeRecognitionDelegate : AnyObject {

    /// Delegate function for food recognition
    /// - Parameters:
    ///   - candidates: Barcode candidates if available
    func recognitionResults(barcodeCandidates: [any PassioNutritionAISDK.BarcodeCandidate]?)
}

public struct Branded : Codable {

    public let owner: String?

    public let productCode: String?

    public let ingredients: String?

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public enum Bridge : String {

    case none

    case flutter

    case reactNative

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension Bridge : Equatable {
}

extension Bridge : Hashable {
}

extension Bridge : RawRepresentable {
}

public enum CapturingDeviceType : CaseIterable {

    case builtInWideAngleCamera

    case builtInTelephotoCamera

    case builtInUltraWideCamera

    case builtInDualCamera

    case builtInDualWideCamera

    case builtInTripleCamera

    public var device: AVCaptureDevice.DeviceType { get }

    public static func supportedDeviceTypes(for position: AVCaptureDevice.Position = .unspecified, preset: AVCaptureSession.Preset = .high) -> [PassioNutritionAISDK.CapturingDeviceType]

    public static func defaultCapturing() -> PassioNutritionAISDK.CapturingDeviceType

    public static func getCapturingDeviceForPhotos(for position: AVCaptureDevice.Position = .back, preset: AVCaptureSession.Preset = .photo) -> PassioNutritionAISDK.CapturingDeviceType

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.CapturingDeviceType, b: PassioNutritionAISDK.CapturingDeviceType) -> Bool

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.CapturingDeviceType]

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.CapturingDeviceType] { get }

    /// Hashes the essential components of this value by feeding them into the
    /// given hasher.
    ///
    /// Implement this method to conform to the `Hashable` protocol. The
    /// components used for hashing must be the same as the components compared
    /// in your type's `==` operator implementation. Call `hasher.combine(_:)`
    /// with each of these components.
    ///
    /// - Important: In your implementation of `hash(into:)`,
    ///   don't call `finalize()` on the `hasher` instance provided,
    ///   or replace it with a different instance.
    ///   Doing so may become a compile-time error in the future.
    ///
    /// - Parameter hasher: The hasher to use when combining the components
    ///   of this instance.
    public func hash(into hasher: inout Hasher)

    /// The hash value.
    ///
    /// Hash values are not guaranteed to be equal across different executions of
    /// your program. Do not save hash values to use during a future execution.
    ///
    /// - Important: `hashValue` is deprecated as a `Hashable` requirement. To
    ///   conform to `Hashable`, implement the `hash(into:)` requirement instead.
    ///   The compiler provides an implementation for `hashValue` for you.
    public var hashValue: Int { get }
}

extension CapturingDeviceType : Equatable {
}

extension CapturingDeviceType : Hashable {
}

public struct Child : Codable {

    public let labelname: String?

    public let displayName: String?

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// The ClassificationCandidate protocol returns the classification candidate result delegate.
public protocol ClassificationCandidate {

    var name: String { get }

    /// PassioID recognized by the MLModel
    var passioID: PassioNutritionAISDK.PassioID { get }

    /// Confidence (0.0 to 1.0) of the associated PassioID recognized by the MLModel
    var confidence: Double { get }

    var alternatives: [any PassioNutritionAISDK.DetectedCandidate] { get }

    /// Mapping ID is mapped ID for personalisation
    var mappingID: PassioNutritionAISDK.PassioID { get set }
}

/// The visual food candidates
public protocol DetectedCandidate {

    var name: String { get }

    /// PassioID recognized by the MLModel
    var passioID: PassioNutritionAISDK.PassioID { get }

    /// Confidence (0.0 to 1.0) of the associated PassioID recognized by the MLModel
    var confidence: Double { get }

    /// boundingBox CGRect representing the predicted bounding box in normalized coordinates.
    var boundingBox: CGRect { get }

    /// The image that the detection was preformed upon
    var croppedImage: UIImage? { get }

    /// Scanned AmountEstimate
    var amountEstimate: (any PassioNutritionAISDK.AmountEstimate)? { get }

    var alternatives: [any PassioNutritionAISDK.DetectedCandidate] { get }

    var mappingID: PassioNutritionAISDK.PassioID { get set }
}

public struct EnsembleArchitecture : Codable {

    public let name: String

    public let structure: [PassioNutritionAISDK.ArchitectureStructure]

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public enum EstimationQuality : String {

    case good

    case fair

    case poor

    case noEstimation

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension EstimationQuality : Equatable {
}

extension EstimationQuality : Hashable {
}

extension EstimationQuality : RawRepresentable {
}

public typealias FileLocalURL = URL

public typealias FileName = String

/// The FoodCandidates protocol returns all four potential candidates. If FoodDetectionConfiguration is not set only visual candidates will be returned.
public protocol FoodCandidates {

    /// The visual candidates returned from the recognition
    var detectedCandidates: [any PassioNutritionAISDK.DetectedCandidate] { get }

    /// The Barcode candidates if available
    var barcodeCandidates: [any PassioNutritionAISDK.BarcodeCandidate]? { get }

    /// The packaged food candidates if available
    var packagedFoodCandidates: [any PassioNutritionAISDK.PackagedFoodCandidate]? { get }

    /// Use stability larger than one, only relevant when using Volume. 
    var deviceStability: Double? { get }
}

/// The FoodCandidates protocol returns all four potential candidates. If FoodDetectionConfiguration is not set only visual candidates will be returned.
public protocol FoodCandidatesWithText : PassioNutritionAISDK.FoodCandidates {

    var observations: [VNRecognizedTextObservation]? { get }
}

/// FoodDetectionConfiguration is need to configure the food detection
public struct FoodDetectionConfiguration {

    /// Only set to false if you don't want to use the ML Models to detect food.
    public var detectVisual: Bool

    /// Select the right Volume Detection Mode
    /// Set to true for detecting barcodes
    public var detectBarcodes: Bool

    /// Set to true for detecting Packaged Food
    public var detectPackagedFood: Bool

    /// Change this if you would like to control the resolution of the image you get back in the delegate. Changing this value will not change the visual recognition results.
    public var sessionPreset: AVCaptureSession.Preset

    /// The frequency of sending images for the recognitions models. The default is set to two pre seconds. Increasing this value will require more resources from the device.
    public var framesPerSecond: PassioNutritionAISDK.PassioNutritionAI.FramesPerSecond

    public init(detectVisual: Bool = true, detectBarcodes: Bool = false, detectPackagedFood: Bool = false)
}

public protocol FoodRecognitionWithTextObservations : AnyObject {

    func recognitionResults(candidates: (any PassioNutritionAISDK.FoodCandidates)?, image: UIImage?, nutritionFacts: PassioNutritionAISDK.PassioNutritionFacts?, observations: [VNRecognizedTextObservation])
}

public enum IconSize : String {

    case px90

    case px180

    case px360

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension IconSize : Equatable {
}

extension IconSize : Hashable {
}

extension IconSize : RawRepresentable {
}

/// InflammatoryEffectData for nutrients data
public struct InflammatoryEffectData : Codable {

    public let foodName: String

    public let name: String

    public let amount: Double

    public let unit: String

    public let inflammatoryEffectScore: Double

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct LabelMetaData : Codable {

    public let displayName: String?

    public let synonyms: [String : [PassioNutritionAISDK.SynonymLang]]?

    public let models: [String]?

    public let labelId: String

    public let description: String?

    public var modelName: String? { get }

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct LabelName : Codable {

    public let labelname: String?

    public let displayName: String?

    public let overrideName: String?

    public let children: [PassioNutritionAISDK.Child]?

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct MeasurementIU {

    public var value: Double

    public let unit: String
}

public enum MoveDirection : String {

    case away

    case ok

    case up

    case down

    case around

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension MoveDirection : Equatable {
}

extension MoveDirection : Hashable {
}

extension MoveDirection : RawRepresentable {
}

public struct NAActionResponse : Codable {

    public var messageId: String?

    public var name: String?

    public var data: String?

    public var extractedIngridient: [PassioNutritionAISDK.PassioAdvisorFoodInfo]? { get }

    public init(messageId: String? = nil, name: String? = nil, data: String? = nil)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct NADataRequest : Codable {

    public var name: String

    public var runId: String

    public var toolCallId: String

    public var respondParameters: String?

    public var daysBack: Int { get }

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct NADataResponse : Codable {

    public var threadId: String

    public var messageId: String

    public var runId: String

    public var toolCallId: String

    public var data: String

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct NAMessage : Codable {

    public var threadId: String

    public var messageId: String

    public var content: String

    public var actionResponse: PassioNutritionAISDK.NAActionResponse?

    public var contentToolHints: [String]?

    public var dataRequest: PassioNutritionAISDK.NADataRequest?

    public init(threadId: String, messageId: String, content: String, actionResponse: PassioNutritionAISDK.NAActionResponse? = nil, contentToolHints: [String]? = nil, dataRequest: PassioNutritionAISDK.NADataRequest? = nil)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public enum NetworkError : Error {

    case decode

    case invalidURL

    case noResponse

    case unauthorized

    case badRequest

    case unexpectedStatusCode

    case serverError

    case custom(String)

    case adivsorError(type: String, error: String)

    public var errorMessage: String { get }
}

/// Passio SDK - Copyright © 2024 Passio Inc. All rights reserved.
public class NutritionAdvisor {

    /// Shared Instance
    public class var shared: PassioNutritionAISDK.NutritionAdvisor { get }

    weak public var delegate: (any PassioNutritionAISDK.NutritionAdvisorDelegate)?

    /// Initiate converstion with Nutrition Advisor
    /// - Parameters:
    ///   - completion: ``NutritionAdvisorStatus`` with sucess or error message
    public func initConversation(completion: @escaping PassioNutritionAISDK.NutritionAdvisorStatus)

    /// Use this method to send message to Nutrition Advisor
    /// - Parameters:
    ///   - message: Message you want to send
    ///   - completion: Response with a success or error message. If the response is successful, you will receive ``NutritionAdvisorResponse`` containing ``PassioAdvisorResponse``.
    public func sendMessage(message: String, completion: @escaping PassioNutritionAISDK.NutritionAdvisorResponse)

    /// Use this method to send image to Nutrition Advisor
    /// - Parameters:
    ///   - image: UIImage you want to send
    ///   - completion: Response with a success or error message. If the response is successful, you will receive ``NutritionAdvisorResponse`` containing ``PassioAdvisorResponse``.
    public func sendImage(image: UIImage, completion: @escaping PassioNutritionAISDK.NutritionAdvisorResponse)

    /// Use this method to fetch ingredients
    /// - Parameters:
    ///   - advisorResponse: Pass ``PassioAdvisorResponse`` to get food info.
    ///   - completion: Response with a success or error message. If the response is successful, you will receive ``NutritionAdvisorResponse`` containing ``PassioAdvisorResponse``.
    public func fetchIngridients(from advisorResponse: PassioNutritionAISDK.PassioAdvisorResponse, completion: @escaping PassioNutritionAISDK.NutritionAdvisorResponse)

    @objc deinit
}

public protocol NutritionAdvisorDelegate : AnyObject {

    func requestedDataForMessage(message: PassioNutritionAISDK.PassioAdvisorResponse) -> String?
}

public typealias NutritionAdvisorIngredientsResponse = (Result<[PassioNutritionAISDK.PassioAdvisorFoodInfo], PassioNutritionAISDK.NetworkError>) -> Void

public typealias NutritionAdvisorResponse = (Result<PassioNutritionAISDK.PassioAdvisorResponse, PassioNutritionAISDK.NetworkError>) -> Void

public typealias NutritionAdvisorStatus = (Result<Bool, PassioNutritionAISDK.NetworkError>) -> Void

/// Implement the NutritionFactsDelegate protocol to receive delegate method from the Nutrition Facts
public protocol NutritionFactsDelegate : AnyObject {

    /// Delegate function for nutrition facts
    /// - Parameters:
    ///   - nutritionFacts: Nutrition Facts
    ///   - text: OCR text
    func recognitionResults(nutritionFacts: PassioNutritionAISDK.PassioNutritionFacts?, text: String?)
}

public struct NutritionPreviewResult : Codable {

    public let portion: PassioNutritionAISDK.Portion?

    public let calories: Double?

    public let carbs: Double?

    public let fat: Double?

    public let protein: Double?

    public let fiber: Double?

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public struct Obfuscator {

    public var obfuscated: [UInt8] { get }

    public static func deobfuscate(obfuscated: [UInt8]) -> [UInt8]

    public static func deobfuscate(obfuscated: [UInt8]) -> String?

    public init(_ unobfuscated: [UInt8])

    public init(_ unobfuscated: String)
}

/// The ObjectDetectionCandidate protocol returns the object detection result
public protocol ObjectDetectionCandidate : PassioNutritionAISDK.ClassificationCandidate {

    /// boundingBox CGRect representing the predicted bounding box in normalized coordinates.
    var boundingBox: CGRect { get }
}

public struct Origin : Codable {

    public let source: String

    public let id: String

    public let dataType: String?

    public let timestamp: String?

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public protocol PackagedFoodCandidate {

    var packagedFoodCode: PassioNutritionAISDK.PackagedFoodCode { get }

    var confidence: Double { get }
}

/// packagedFoodCode (typealias String) is the string representation of the PackagedFoodCode id
public typealias PackagedFoodCode = String

/// The result of an API call together with the metadata of the response that produced it.
public struct PassioAIResponse<T> {

    public let value: T

    public let metadata: PassioNutritionAISDK.PassioResponseMetadata
}

/// An error returned by the Passio API, or an SDK-side failure (`statusCode == 0`).
public struct PassioAPIError : Error {

    /// HTTP status code. `0` for network and other SDK-side failures.
    public let statusCode: Int

    /// The API's error code (e.g. `MODEL_NOT_FOUND`, `ZDR_MODEL_NOT_ALLOWED`, `insufficient_tokens`)
    /// or an SDK code (`network`, `decode`, `timeout`, `cancelled`).
    public let code: String?

    public let message: String

    /// The rejected model, for `MODEL_NOT_FOUND` and `ZDR_MODEL_NOT_ALLOWED`.
    public let model: String?

    public let requestId: String?

    /// Set when waiting for a long-running job times out, so polling can be resumed later.
    public let executionId: String?

    /// The account is out of tokens (402 `insufficient_tokens`, or 429).
    public var isOutOfTokens: Bool { get }

    /// The requested model was rejected (`MODEL_NOT_FOUND` or `ZDR_MODEL_NOT_ALLOWED`).
    public var isModelRejected: Bool { get }

    /// The route needs a unified Passio key.
    public var requiresUnifiedKey: Bool { get }
}

extension PassioAPIError : LocalizedError {

    /// A localized message describing what error occurred.
    public var errorDescription: String? { get }
}

/// Implement to receive account usage updates. Used to monitor total monthly
/// tokens, used tokens and how many tokens the last request used.
public protocol PassioAccountDelegate : AnyObject {

    func tokenBudgetUpdated(tokenBudget: PassioNutritionAISDK.PassioTokenBudget)

    /// Called for every API response the SDK receives, after the method's own completion.
    /// Called on a background thread.
    func responseReceived(metadata: PassioNutritionAISDK.PassioResponseMetadata)
}

extension PassioAccountDelegate {

    /// Called for every API response the SDK receives, after the method's own completion.
    /// Called on a background thread.
    public func responseReceived(metadata: PassioNutritionAISDK.PassioResponseMetadata)
}

public struct PassioAdvisorFoodInfo : Codable {

    public let recognisedName: String

    public let portionSize: String

    public let weightGrams: Double

    public var foodDataInfo: PassioNutritionAISDK.PassioFoodDataInfo? { get }

    public let packagedFoodItem: PassioNutritionAISDK.PassioFoodItem?

    public let productCode: String?

    public let mealName: String?

    public let componentName: String?

    public let resultType: PassioNutritionAISDK.PassioFoodResultType?

    /// The `X-Request-ID` of the response this came from. Use it for `sendFeedback`.
    public var requestId: String? { get }

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

extension PassioAdvisorFoodInfo {

    /// Feedback on this item. `itemRef` defaults to the recognised name. `nil` without a request id.
    public func feedback(_ label: PassioNutritionAISDK.PassioFeedbackLabel, itemRef: String? = nil, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback?
}

public struct PassioAdvisorResponse : Codable {

    public var threadId: String

    public var messageId: String

    public var markupContent: String

    public var rawContent: String

    public var tools: [String]?

    public var extractedIngredients: [PassioNutritionAISDK.PassioAdvisorFoodInfo]?

    public var dataRequest: PassioNutritionAISDK.NADataRequest?

    public init?(message: PassioNutritionAISDK.NAMessage?)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// A ready-made button for an affiliate link. For native UIs, load `imageUrl` with your image loader.
public struct PassioAffiliateButton {

    public static let defaultButton: String

    public static let ctaWhite: String

    public static let ctaLight: String

    public static let ctaDark: String

    public static let carrotIcon: String

    /// An open string; known values are the static constants on this type.
    public let id: String

    public let label: String

    public let description: String

    public let altText: String

    public let imageUrl: String

    public let hoverImageUrl: String?

    /// An `<a>` snippet that already points at the redirect URL.
    public let html: String

    /// A Markdown image link that already points at the redirect URL.
    public let markdown: String
}

/// A shoppable cart link. Always use the Passio redirect URL. Raw partner URLs are not returned
/// and must not be built by hand.
public struct PassioAffiliateLink {

    /// The Passio redirect URL (`passio_redirect_url`). Opening it records a click, then redirects to the partner.
    public let redirectUrl: String

    /// The partner, e.g. "instacart". More partners may be added.
    public let affiliate: String

    /// Drop-in buttons. Empty for partners without hosted assets.
    public let buttonOptions: [PassioNutritionAISDK.PassioAffiliateButton]

    /// Attribution details, for debugging only.
    public let trackingContext: [String : String]?

    /// `redirectUrl` with `?source=` added for click attribution, e.g. `"meal_plan_screen"`.
    public func redirectUrl(source: String) -> String
}

/// Optional landing-page and attribution settings for `createAffiliateLink`.
public struct PassioAffiliateLinkOptions {

    /// Landing page heading. The server default is "My Passio Meal Plan".
    public var title: String?

    /// A 500×500 hero image URL.
    public var imageUrl: String?

    /// Which surface made the link. Defaults to the SDK platform (`ios-sdk`, `flutter-sdk` or `rn-sdk`).
    public var sourceTool: String?

    public var cartId: String?

    public var campaign: String?

    public init(title: String? = nil, imageUrl: String? = nil, sourceTool: String? = nil, cartId: String? = nil, campaign: String? = nil)
}

/// PassioAlternative is an alternative to a food from the Database
public struct PassioAlternative : Codable, Equatable, Hashable {

    public var passioID: PassioNutritionAISDK.PassioID

    public var name: String

    public var quantity: Double?

    public var unitName: String?

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioAlternative, b: PassioNutritionAISDK.PassioAlternative) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Hashes the essential components of this value by feeding them into the
    /// given hasher.
    ///
    /// Implement this method to conform to the `Hashable` protocol. The
    /// components used for hashing must be the same as the components compared
    /// in your type's `==` operator implementation. Call `hasher.combine(_:)`
    /// with each of these components.
    ///
    /// - Important: In your implementation of `hash(into:)`,
    ///   don't call `finalize()` on the `hasher` instance provided,
    ///   or replace it with a different instance.
    ///   Doing so may become a compile-time error in the future.
    ///
    /// - Parameter hasher: The hasher to use when combining the components
    ///   of this instance.
    public func hash(into hasher: inout Hasher)

    /// The hash value.
    ///
    /// Hash values are not guaranteed to be equal across different executions of
    /// your program. Do not save hash values to use during a future execution.
    ///
    /// - Important: `hashValue` is deprecated as a `Hashable` requirement. To
    ///   conform to `Hashable`, implement the `hash(into:)` requirement instead.
    ///   The compiler provides an implementation for `hashValue` for you.
    public var hashValue: Int { get }

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// Returned by methods that wait for a long-running job. Call `cancel()` to stop waiting;
/// the completion then receives an error with `code == "cancelled"`. The job itself keeps
/// running on the server and can be resumed with its `executionId`.
final public class PassioCancellable {

    final public var isCancelled: Bool { get }

    final public func cancel()

    @objc deinit
}

/// Status of a long-running AI job (meal plans, GI coach).
public enum PassioChainStatus : String {

    case pending

    case running

    case completed

    case failed

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioChainStatus : Equatable {
}

extension PassioChainStatus : Hashable {
}

extension PassioChainStatus : RawRepresentable {
}

/// A data-quality concern code, as found in `PassioFoodDataInfo.concerns`.
public struct PassioConcernCode {

    public let code: Int

    /// e.g. `SUSPECT_CALORIES`.
    public let name: String

    public let description: String

    public let severity: Int
}

public struct PassioConditionVerdict {

    public let condition: String

    public let verdict: PassioNutritionAISDK.PassioConditionVerdictType

    public let summary: String

    public let concerns: [String]

    public let keyNutrients: [String]

    public let portionGuidance: String

    public let saferSwaps: [String]
}

public enum PassioConditionVerdictType : String {

    case goodFit

    case okInModeration

    case limit

    case avoid

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioConditionVerdictType : Equatable {
}

extension PassioConditionVerdictType : Hashable {
}

extension PassioConditionVerdictType : RawRepresentable {
}

/// PassioConfiguration is needed configure the SDK with the following options:
public struct PassioConfiguration : Equatable {

    /// This is the key you have received from Passio. A valid key must be used.
    public var key: String

    /// If you have chosen to remove the files from the SDK and provide the SDK different URLs for this files please use this variable.
    public var filesLocalURLs: [PassioNutritionAISDK.FileLocalURL]?

    /// If you set this option to true, the SDK will download the models relevant for this version from Passio's bucket.
    public var sdkDownloadsModels: Bool

    /// If you set this option to true, the SDK will not download the ML models and Visual and Packaged food detection won't work, only Barcode and NutritionFacts will work.
    public var remoteOnly: Bool

    /// If you have problems configuring the SDK, set debugMode = 1 to get more debugging information.
    public var debugMode: Int

    /// If you set allowInternetConnection = false without working with Passio the SDK will not work. The SDK will not connect to the internet for key validations, barcode data and packaged food data.
    public var allowInternetConnection: Bool

    /// If you are bridging the SDK via ReactNative or Flutter, please set accordingly.
    public var bridge: PassioNutritionAISDK.Bridge

    /// Set the base URL of the target proxy endpoint
    public var proxyUrl: String?

    /// Set the needed headers to all of the requests
    public var proxyHeaders: [String : String]?

    /// Default model tag for text AI routes (`?model=`). Valid tags come from the Passio models list.
    /// A call's `PassioRequestOptions.model` overrides it. `nil` uses the server default.
    public var textModel: String?

    /// Default model tag for image, video and audio AI routes. A call's `PassioRequestOptions.model` overrides it.
    public var imageModel: String?

    /// When `true`, opening a search or recognition result with `fetchFoodItemFor(foodDataInfo:)` or
    /// `fetchFoodItemFor(refCode:)` sends `click` feedback (`itemRef` = refCode) for the request that returned it.
    /// Sent at most once per request and refCode per session. Off by default.
    public var autoFeedback: Bool

    public init(key: String = "")

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioConfiguration, b: PassioNutritionAISDK.PassioConfiguration) -> Bool
}

public enum PassioCookingHeat : String {

    case none

    case low

    case mediumLow

    case medium

    case mediumHigh

    case high

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioCookingHeat : Equatable {
}

extension PassioCookingHeat : Hashable {
}

extension PassioCookingHeat : RawRepresentable {
}

public struct PassioDailyReviewResult {

    public let summary: String

    /// 0–100
    public let score: Int

    public let estimatedTotals: PassioNutritionAISDK.PassioNutritionEstimate?

    /// `nil` without targets.
    public let remainingTargets: PassioNutritionAISDK.PassioNutritionEstimate?

    public let highlights: [String]

    public let flags: [PassioNutritionAISDK.PassioNutrientFlag]

    public let nextMealIdeas: [PassioNutritionAISDK.PassioNextMealIdea]

    public let tips: [String]

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

public enum PassioDataSource : Equatable {

    case passio

    case edamamIngredients

    case edamamRecipes

    case nutritionix

    case nutritionixBranded

    /// Any other source name the API accepts.
    case custom(String)

    public var rawValue: String { get }

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioDataSource, b: PassioNutritionAISDK.PassioDataSource) -> Bool
}

public struct PassioDataSourceConfig : Equatable {

    public var name: PassioNutritionAISDK.PassioDataSource

    /// `requestResultCount`. `0` disables the source.
    public var resultCount: Int

    public init(name: PassioNutritionAISDK.PassioDataSource, resultCount: Int)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioDataSourceConfig, b: PassioNutritionAISDK.PassioDataSourceConfig) -> Bool
}

public struct PassioDetectedPantryItem {

    public let name: String

    /// E.g. "about 6", "half a bag".
    public let quantity: String

    public let source: PassioNutritionAISDK.PassioPantryItemSource

    /// 0–1
    public let confidence: Double

    public let expiringSoon: Bool
}

/// A meal extracted from text or a photo, grouped into components (e.g. "salad", "dressing").
public struct PassioExtractedMeal {

    /// Empty when no food was found.
    public let mealName: String

    public let components: [PassioNutritionAISDK.PassioExtractedMealComponent]

    public var requestId: String? { get }
}

public struct PassioExtractedMealComponent {

    public let componentName: String

    /// Pass one to `fetchFoodItemFor(foodDataInfo:)` for full nutrition.
    public let foods: [PassioNutritionAISDK.PassioFoodDataInfo]
}

/// Feedback on an earlier AI result, identified by the response's request id.
/// Send it with `PassioNutritionAI.shared.sendFeedback(_:)`.
public struct PassioFeedback {

    /// The `X-Request-ID` of the response being rated (`PassioResponseMetadata.requestId`).
    /// For meal plans and the GI coach, use the start call's request id.
    public var requestId: String

    public var label: PassioNutritionAISDK.PassioFeedbackLabel

    /// −1 to 1. When `nil`, the server uses the label's default score.
    public var score: Double?

    /// Which item in the result (an ingredient name, a `refCode`, a meal title). Up to 500 characters.
    public var itemRef: String?

    /// Free text, such as what an edited item became. Up to 4000 characters.
    public var note: String?

    /// Any JSON object, up to 8 KB.
    public var metadata: [String : Any]?

    /// Makes retries idempotent. Defaults to a new UUID.
    public var clientEventId: String

    public init(requestId: String, label: PassioNutritionAISDK.PassioFeedbackLabel, score: Double? = nil, itemRef: String? = nil, note: String? = nil, metadata: [String : Any]? = nil, clientEventId: String = UUID().uuidString)

    public static func accepted(_ requestId: String, itemRef: String? = nil) -> PassioNutritionAISDK.PassioFeedback

    public static func edited(_ requestId: String, itemRef: String? = nil, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback

    public static func rejected(_ requestId: String, itemRef: String? = nil) -> PassioNutritionAISDK.PassioFeedback

    public static func thumbsUp(_ requestId: String, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback

    public static func thumbsDown(_ requestId: String, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback

    public static func click(_ requestId: String, itemRef: String? = nil) -> PassioNutritionAISDK.PassioFeedback

    public static func logged(_ requestId: String, itemRef: String? = nil) -> PassioNutritionAISDK.PassioFeedback

    public static func saved(_ requestId: String) -> PassioNutritionAISDK.PassioFeedback

    public static func copied(_ requestId: String) -> PassioNutritionAISDK.PassioFeedback
}

public struct PassioFeedbackDetail {

    public let requestId: String

    public let trace: [String : Any]?

    public let feedback: [PassioNutritionAISDK.PassioStoredFeedback]
}

public enum PassioFeedbackForwardStatus : String {

    case pending

    case sending

    case sent

    case partial

    case rejected

    case failed

    case notApplicable

    case noTrace

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioFeedbackForwardStatus : Equatable {
}

extension PassioFeedbackForwardStatus : Hashable {
}

extension PassioFeedbackForwardStatus : RawRepresentable {
}

/// What the user did with an AI result. Feedback is free and improves the models.
/// Custom labels must match `^[a-z0-9_-]{1,32}$`; the server stores them with score 0 unless a score is given.
public enum PassioFeedbackLabel : Hashable {

    /// Default score 1.0
    case purchase

    /// Default score 1.0
    case conversion

    /// Default score 0.8
    case accepted

    /// Default score 0.8
    case logged

    /// Default score 0.8
    case thumbsUp

    /// Default score 0.8
    case good

    /// Default score 0.6
    case click

    /// Default score 0.6
    case saved

    /// Default score 0.4
    case copied

    /// Default score 0
    case neutral

    /// Default score −0.2
    case ignored

    /// Default score −0.3
    case edited

    /// Default score −0.8
    case rejected

    /// Default score −0.8
    case discarded

    /// Default score −0.8
    case thumbsDown

    /// Default score −0.8
    case bad

    /// Default score −1.0
    case reported

    case custom(String)

    public init(rawValue: String)

    public var rawValue: String { get }

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioFeedbackLabel, b: PassioNutritionAISDK.PassioFeedbackLabel) -> Bool

    /// Hashes the essential components of this value by feeding them into the
    /// given hasher.
    ///
    /// Implement this method to conform to the `Hashable` protocol. The
    /// components used for hashing must be the same as the components compared
    /// in your type's `==` operator implementation. Call `hasher.combine(_:)`
    /// with each of these components.
    ///
    /// - Important: In your implementation of `hash(into:)`,
    ///   don't call `finalize()` on the `hasher` instance provided,
    ///   or replace it with a different instance.
    ///   Doing so may become a compile-time error in the future.
    ///
    /// - Parameter hasher: The hasher to use when combining the components
    ///   of this instance.
    public func hash(into hasher: inout Hasher)

    /// The hash value.
    ///
    /// Hash values are not guaranteed to be equal across different executions of
    /// your program. Do not save hash values to use during a future execution.
    ///
    /// - Important: `hashValue` is deprecated as a `Hashable` requirement. To
    ///   conform to `Hashable`, implement the `hash(into:)` requirement instead.
    ///   The compiler provides an implementation for `hashValue` for you.
    public var hashValue: Int { get }
}

public struct PassioFeedbackReceipt {

    public let created: [PassioNutritionAISDK.PassioStoredFeedback]

    public let rejected: [PassioNutritionAISDK.PassioFeedbackRejection]

    /// `true` when delivery could not be confirmed and the feedback remains queued for retry.
    public let queued: Bool
}

public struct PassioFeedbackRejection {

    /// Index of the item in the array passed to `sendFeedback`.
    public let index: Int

    public let requestId: String

    public let error: String
}

public struct PassioFoodAmount : Codable {

    public var servingSizes: [PassioNutritionAISDK.PassioServingSize]

    public var servingUnits: [PassioNutritionAISDK.PassioServingUnit]

    public var selectedUnit: String

    public var selectedQuantity: Double

    public static let SERVING_UNIT_NAME: String

    public init(servingSizes: [PassioNutritionAISDK.PassioServingSize], servingUnits: [PassioNutritionAISDK.PassioServingUnit])

    public func weight() -> Measurement<UnitMass>

    public func weightGrams() -> Double

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct PassioFoodConditionCheckResult {

    public let foodName: String

    public let identifiedFrom: String

    public let estimatedNutrition: PassioNutritionAISDK.PassioNutritionEstimate?

    public let verdicts: [PassioNutritionAISDK.PassioConditionVerdict]

    public let overallSummary: String

    /// Always display this with the verdicts.
    public let disclaimer: String

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

public struct PassioFoodDataInfo : Codable {

    public let brandName: String

    public let foodName: String

    public let iconID: PassioNutritionAISDK.PassioID

    public let labelId: String

    public let resultId: String

    public let score: Double

    public let scoredName: String

    public let type: String

    public let nutritionPreview: PassioNutritionAISDK.PassioSearchNutritionPreview?

    public let isShortName: Bool

    public let refCode: String

    public let tags: [String]?

    public let concerns: [Int]?

    /// The `X-Request-ID` of the response this came from. Use it for `sendFeedback`.
    public var requestId: String? { get }

    /// The API's full name for this food (translated when a language is set). `nil` when the API sent none.
    /// `foodName` is the short name in English when one exists; to show the same name on every
    /// platform, use `displayName ?? foodName`.
    public var displayName: String? { get }

    /// The API's short name for this food. `nil` when the API sent none.
    public var shortName: String? { get }

    public init(foodName: String, brandName: String, iconID: PassioNutritionAISDK.PassioID, score: Double, scoredName: String, labelId: String, type: String, resultId: String, nutritionPreview: PassioNutritionAISDK.PassioSearchNutritionPreview?, isShortName: Bool, refCode: String, tags: [String]?, concerns: [Int]?)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

extension PassioFoodDataInfo {

    /// Feedback on this result (e.g. `.click` or `.logged`). `itemRef` defaults to the `refCode`.
    /// `nil` without a request id.
    public func feedback(_ label: PassioNutritionAISDK.PassioFeedbackLabel, itemRef: String? = nil, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback?
}

public struct PassioFoodItem : Codable {

    public let id: String

    public let scannedId: PassioNutritionAISDK.PassioID

    public let name: String

    public let details: String

    public let iconId: String

    public let licenseCopy: String

    public var amount: PassioNutritionAISDK.PassioFoodAmount

    public var ingredients: [PassioNutritionAISDK.PassioIngredient]

    public let refCode: String

    public var tags: [String]?

    /// The API's full name for this food: the food's `displayName`, or the product name for barcode
    /// and packaged-product results. `nil` for items the SDK builds itself (grouped recipes,
    /// nutrition facts) or that apps create. `name` can be the short name; to show the same name on
    /// every platform, use `displayName ?? name`.
    public var displayName: String? { get }

    public var foodItemName: String { get }

    public init(id: String, scannedId: PassioNutritionAISDK.PassioID = "", name: String, details: String, iconId: String, licenseCopy: String = "", amount: PassioNutritionAISDK.PassioFoodAmount, ingredients: [PassioNutritionAISDK.PassioIngredient], refCode: String, tags: [String]? = nil)

    public func nutrients(weight: Measurement<UnitMass>) -> PassioNutritionAISDK.PassioNutrients

    public func nutrientsSelectedSize() -> PassioNutritionAISDK.PassioNutrients

    public func nutrientsReference() -> PassioNutritionAISDK.PassioNutrients

    public func ingredientWeight() -> Measurement<UnitMass>

    @discardableResult
    public mutating func setSelected(unit: String, quantity: Double) -> Bool

    @discardableResult
    public mutating func setSelectedUnit(_ unit: String) -> Bool

    public mutating func setSelectedQuantity(_ quantity: Double)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// PassioFoodItemData contains all the information for a Food Item Data.
public struct PassioFoodItemData : Equatable, Codable {

    public var passioID: PassioNutritionAISDK.PassioID { get }

    public var name: String

    public var tags: [String]? { get }

    public var selectedQuantity: Double { get }

    public var selectedUnit: String { get }

    public var entityType: PassioNutritionAISDK.PassioIDEntityType { get }

    public var servingUnits: [PassioNutritionAISDK.PassioServingUnit] { get }

    public var servingSizes: [PassioNutritionAISDK.PassioServingSize] { get }

    public var ingredientsDescription: String? { get }

    public var barcode: PassioNutritionAISDK.Barcode? { get }

    public var foodOrigins: [PassioNutritionAISDK.PassioFoodOrigin]? { get }

    public var isOpenFood: Bool { get }

    public var confusionAlternatives: [PassioNutritionAISDK.PassioID]? { get }

    public var invisibleIngredients: [PassioNutritionAISDK.PassioID]? { get }

    public var computedWeight: Measurement<UnitMass> { get }

    public var parents: [PassioNutritionAISDK.PassioAlternative]? { get }

    public var parentsPassioID: [PassioNutritionAISDK.PassioID]? { get }

    public var children: [PassioNutritionAISDK.PassioAlternative]? { get }

    public var childrenPassioID: [PassioNutritionAISDK.PassioID]? { get }

    public var siblings: [PassioNutritionAISDK.PassioAlternative]? { get }

    public var siblingsPassioID: [PassioNutritionAISDK.PassioID]? { get }

    public var totalCalories: Measurement<UnitEnergy>? { get }

    public var totalCarbs: Measurement<UnitMass>? { get }

    public var totalFat: Measurement<UnitMass>? { get }

    public var totalProteins: Measurement<UnitMass>? { get }

    public var totalSaturatedFat: Measurement<UnitMass>? { get }

    public var totalTransFat: Measurement<UnitMass>? { get }

    public var totalMonounsaturatedFat: Measurement<UnitMass>? { get }

    public var totalPolyunsaturatedFat: Measurement<UnitMass>? { get }

    public var totalCholesterol: Measurement<UnitMass>? { get }

    public var totalSodium: Measurement<UnitMass>? { get }

    public var totalFibers: Measurement<UnitMass>? { get }

    public var totalSugars: Measurement<UnitMass>? { get }

    public var totalSugarsAdded: Measurement<UnitMass>? { get }

    public var totalVitaminD: Measurement<UnitMass>? { get }

    public var totalCalcium: Measurement<UnitMass>? { get }

    public var totalIron: Measurement<UnitMass>? { get }

    public var totalPotassium: Measurement<UnitMass>? { get }

    public var totalVitaminA: PassioNutritionAISDK.MeasurementIU? { get }

    public var totalVitaminC: Measurement<UnitMass>? { get }

    public var totalAlcohol: Measurement<UnitMass>? { get }

    public var totalSugarAlcohol: Measurement<UnitMass>? { get }

    public var totalVitaminB12Added: Measurement<UnitMass>? { get }

    public var totalVitaminB12: Measurement<UnitMass>? { get }

    public var totalVitaminB6: Measurement<UnitMass>? { get }

    public var totalVitaminE: Measurement<UnitMass>? { get }

    public var totalVitaminEAdded: Measurement<UnitMass>? { get }

    public var totalMagnesium: Measurement<UnitMass>? { get }

    public var totalPhosphorus: Measurement<UnitMass>? { get }

    public var totalIodine: Measurement<UnitMass>? { get }

    public var summary: String { get }

    public mutating func setFoodItemDataServingSize(unit: String, quantity: Double) -> Bool

    public mutating func setServingUnitKeepWeight(unitName: String) -> Bool

    public init(upcProduct: PassioNutritionAISDK.UPCProduct)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioFoodItemData, b: PassioNutritionAISDK.PassioFoodItemData) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public enum PassioFoodItemDataError : LocalizedError {

    case noValidPortion

    /// A localized message describing what error occurred.
    public var errorDescription: String? { get }

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioFoodItemDataError, b: PassioNutritionAISDK.PassioFoodItemDataError) -> Bool

    /// Hashes the essential components of this value by feeding them into the
    /// given hasher.
    ///
    /// Implement this method to conform to the `Hashable` protocol. The
    /// components used for hashing must be the same as the components compared
    /// in your type's `==` operator implementation. Call `hasher.combine(_:)`
    /// with each of these components.
    ///
    /// - Important: In your implementation of `hash(into:)`,
    ///   don't call `finalize()` on the `hasher` instance provided,
    ///   or replace it with a different instance.
    ///   Doing so may become a compile-time error in the future.
    ///
    /// - Parameter hasher: The hasher to use when combining the components
    ///   of this instance.
    public func hash(into hasher: inout Hasher)

    /// The hash value.
    ///
    /// Hash values are not guaranteed to be equal across different executions of
    /// your program. Do not save hash values to use during a future execution.
    ///
    /// - Important: `hashValue` is deprecated as a `Hashable` requirement. To
    ///   conform to `Hashable`, implement the `hash(into:)` requirement instead.
    ///   The compiler provides an implementation for `hashValue` for you.
    public var hashValue: Int { get }
}

extension PassioFoodItemDataError : Equatable {
}

extension PassioFoodItemDataError : Hashable {
}

public struct PassioFoodMetadata : Codable {

    public var foodOrigins: [PassioNutritionAISDK.PassioFoodOrigin]?

    public var barcode: PassioNutritionAISDK.Barcode?

    public var ingredientsDescription: String?

    public var tags: [String]?

    public var concerns: [Int]?

    public init(foodOrigins: [PassioNutritionAISDK.PassioFoodOrigin]? = nil, barcode: PassioNutritionAISDK.Barcode? = nil, ingredientsDescription: String? = nil, tags: [String]? = nil, concerns: [Int]? = nil)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct PassioFoodOrigin : Codable, Equatable {

    public let id: String

    public let source: String

    public var licenseCopy: String?

    public init(id: String, source: String, licenseCopy: String? = nil)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioFoodOrigin, b: PassioNutritionAISDK.PassioFoodOrigin) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// PassioFoodRecipe contains the list of ingredient and their amounts 
public struct PassioFoodRecipe : Equatable, Codable {

    public var passioID: PassioNutritionAISDK.PassioID { get }

    public var name: String { get }

    public var servingSizes: [PassioNutritionAISDK.PassioServingSize] { get }

    public var servingUnits: [PassioNutritionAISDK.PassioServingUnit] { get }

    public var selectedUnit: String { get }

    public var selectedQuantity: Double { get }

    public var isOpenFood: Bool { get }

    public var foodItems: [PassioNutritionAISDK.PassioFoodItemData] { get }

    public var computedWeight: Measurement<UnitMass> { get }

    public init(passioID: PassioNutritionAISDK.PassioID, name: String, foodItems: [PassioNutritionAISDK.PassioFoodItemData], selectedUnit: String, selectedQuantity: Double, servingSizes: [PassioNutritionAISDK.PassioServingSize], servingUnits: [PassioNutritionAISDK.PassioServingUnit])

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioFoodRecipe, b: PassioNutritionAISDK.PassioFoodRecipe) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// A reference to a Passio food. Fetch the full item with `fetchFoodItemFor(refCode:)`.
public struct PassioFoodRef {

    public let displayName: String

    public let refCode: String
}

public enum PassioFoodResultType : String, CaseIterable, Codable {

    case barcode

    case nutritionFacts

    case foodItem

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioFoodResultType]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioFoodResultType] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioFoodResultType : Equatable {
}

extension PassioFoodResultType : Hashable {
}

extension PassioFoodResultType : RawRepresentable {
}

/// Every tag a food can carry. Use the values in `PassioSearchConfiguration`'s tag filters.
public struct PassioFoodTagCatalog {

    public let groups: [PassioNutritionAISDK.PassioFoodTagGroup]

    /// Every valid tag, de-duplicated.
    public let tags: [String]
}

/// One group of the food tag catalog, e.g. `allergen` or `diet_pattern`.
public struct PassioFoodTagGroup {

    /// Stable machine key, e.g. `allergen`, `claim`, `keto`.
    public let key: String

    public let label: String

    public let description: String

    /// Whether several tags from this group can apply to one food.
    public let multiple: Bool

    /// Whether Passio's pipeline derives these tags (keto and UPF scores) rather than setting them by hand.
    public let autoApplied: Bool

    public let tags: [String]
}

/// Where a food characteristic comes from.
public enum PassioGICoachBasis : String {

    case stated

    case productRecord

    case typicalForFood

    case dependsOnDetails

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioGICoachBasis : Equatable {
}

extension PassioGICoachBasis : Hashable {
}

extension PassioGICoachBasis : RawRepresentable {
}

public struct PassioGICoachCharacteristic {

    /// e.g. `fat_content`.
    public let code: String

    public let explanation: String

    public let basis: PassioNutritionAISDK.PassioGICoachBasis

    public let recordIds: [String]
}

/// A food from the user's log. `id` and `mealId` come back in `PassioGICoachMeal.foodIds` / `mealId`,
/// so keep them to match descriptions to the log.
public struct PassioGICoachFood {

    public var id: String

    public var name: String

    public var mealId: String

    /// e.g. "1 burger".
    public var portionDescription: String?

    /// Any JSON value, e.g. an array of ingredient names.
    public var ingredients: Any?

    /// Any JSON value, e.g. `["calories": 550]`.
    public var nutrition: Any?

    public init(id: String, name: String, mealId: String, portionDescription: String? = nil, ingredients: Any? = nil, nutrition: Any? = nil)

    /// A food from a recognition result. Pass your log entry's id as `id` to match the answer's `foodIds`
    /// back to it; without one, a new UUID is used (read it from the returned value).
    public static func from(_ foodInfo: PassioNutritionAISDK.PassioAdvisorFoodInfo, mealId: String, id: String? = nil) -> PassioNutritionAISDK.PassioGICoachFood

    /// A food item with its selected serving. Pass your log entry's id as `id` to match the answer's `foodIds`
    /// back to it; without one, a new UUID is used (read it from the returned value).
    public static func from(_ item: PassioNutritionAISDK.PassioFoodItem, mealId: String, id: String? = nil) -> PassioNutritionAISDK.PassioGICoachFood
}

public struct PassioGICoachFoodDetails {

    public let scope: String

    public let summary: String

    public let meals: [PassioNutritionAISDK.PassioGICoachMeal]
}

public struct PassioGICoachHealthNote {

    public let kind: PassioNutritionAISDK.PassioGICoachHealthNoteKind

    /// Show exactly as given.
    public let text: String
}

public enum PassioGICoachHealthNoteKind : String {

    case standard

    case crisis

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioGICoachHealthNoteKind : Equatable {
}

extension PassioGICoachHealthNoteKind : Hashable {
}

extension PassioGICoachHealthNoteKind : RawRepresentable {
}

public enum PassioGICoachLanguage : String, CaseIterable {

    case en

    case fr

    case he

    case el

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioGICoachLanguage]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioGICoachLanguage] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioGICoachLanguage : Equatable {
}

extension PassioGICoachLanguage : Hashable {
}

extension PassioGICoachLanguage : RawRepresentable {
}

public enum PassioGICoachLanguageMode : String, CaseIterable {

    /// Always answer in English.
    case english

    /// Answer in the region's language.
    case regional

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioGICoachLanguageMode]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioGICoachLanguageMode] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioGICoachLanguageMode : Equatable {
}

extension PassioGICoachLanguageMode : Hashable {
}

extension PassioGICoachLanguageMode : RawRepresentable {
}

public struct PassioGICoachMeal {

    /// The `PassioGICoachFood.mealId` it describes, if foods were sent.
    public let mealId: String?

    /// The `PassioGICoachFood.id`s it describes.
    public let foodIds: [String]

    public let foodIdentified: [String]

    public let description: String

    public let characteristics: [PassioNutritionAISDK.PassioGICoachCharacteristic]

    public let uncertainties: [String]
}

/// The regional knowledge the coach answers from. Without one, the product localization's country decides, else `na`.
public enum PassioGICoachRegion : String, CaseIterable {

    case na

    case gb

    case fr

    case il

    case gr

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioGICoachRegion]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioGICoachRegion] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioGICoachRegion : Equatable {
}

extension PassioGICoachRegion : Hashable {
}

extension PassioGICoachRegion : RawRepresentable {
}

/// What to ask the GI coach. Send at least one of `question`, `foodText`, `foods`, `barcodes`, `images` or `imageUrls`.
///
/// The coach is non-clinical: don't present it as a way to report symptoms or medicines.
public struct PassioGICoachRequest {

    public var region: PassioNutritionAISDK.PassioGICoachRegion?

    public var question: String?

    /// A free-text food log, e.g. "Cheeseburger and large fries".
    public var foodText: String?

    public var foods: [PassioNutritionAISDK.PassioGICoachFood]?

    public var barcodes: [String]?

    public var dietaryConstraints: String?

    public var preferences: String?

    public var additionalContext: String?

    public var outputLanguage: PassioNutritionAISDK.PassioGICoachLanguage?

    public var languageMode: PassioNutritionAISDK.PassioGICoachLanguageMode?

    /// `nil` returns every section.
    public var responseSections: [PassioNutritionAISDK.PassioGICoachSection]?

    /// At most 4. Resized to 512 px and sent as JPEG.
    public var images: [UIImage]?

    /// `https://` links or `data:image/…` base64 values.
    public var imageUrls: [String]?

    /// Your own id for the request. Defaults to the call's `X-Request-ID`.
    public var requestId: String?

    /// Stored with the run, e.g. `["source": "my-app"]`. Must be a JSON object.
    public var metadata: [String : Any]?

    public init(region: PassioNutritionAISDK.PassioGICoachRegion? = nil, question: String? = nil, foodText: String? = nil, foods: [PassioNutritionAISDK.PassioGICoachFood]? = nil, barcodes: [String]? = nil, dietaryConstraints: String? = nil, preferences: String? = nil, additionalContext: String? = nil, outputLanguage: PassioNutritionAISDK.PassioGICoachLanguage? = nil, languageMode: PassioNutritionAISDK.PassioGICoachLanguageMode? = nil, responseSections: [PassioNutritionAISDK.PassioGICoachSection]? = nil, images: [UIImage]? = nil, imageUrls: [String]? = nil, requestId: String? = nil, metadata: [String : Any]? = nil)
}

/// The coach's answer.
///
/// Display rules:
/// - Show `healthNote.text` exactly as given. When `healthNote.kind == .crisis`, show it prominently and nothing else.
/// - Always show `disclaimer`.
/// - Lay the answer out right to left when `isRightToLeft` (Hebrew).
public struct PassioGICoachResponse {

    public let schemaVersion: String

    public let responseKind: PassioNutritionAISDK.PassioGICoachResponseKind

    /// e.g. "GB".
    public let region: String

    /// e.g. "en" or "he".
    public let outputLanguage: String

    public let shortAnswer: String?

    public let longAnswer: String?

    public let keyPoints: [String]

    /// `nil` for general questions.
    public let foodDetails: PassioNutritionAISDK.PassioGICoachFoodDetails?

    public let practicalTips: [PassioNutritionAISDK.PassioGICoachTip]

    public let followUpQuestions: [String]

    public let healthNote: PassioNutritionAISDK.PassioGICoachHealthNote?

    public let limitations: [String]

    /// Always display it.
    public let disclaimer: String

    public let sources: [PassioNutritionAISDK.PassioGICoachSource]

    /// Versions and ids of the prompt and knowledge that produced the answer.
    public let metadata: [String : Any]

    /// Whether the answer is in a right-to-left language (Hebrew).
    public var isRightToLeft: Bool { get }
}

public enum PassioGICoachResponseKind : String {

    case foodInformation

    case generalQuestion

    case mixed

    case scopeBoundary

    case insufficientInformation

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioGICoachResponseKind : Equatable {
}

extension PassioGICoachResponseKind : Hashable {
}

extension PassioGICoachResponseKind : RawRepresentable {
}

/// A GI coach run. Poll with `fetchGICoachRun` until `status` is `.completed` or `.failed`, or use `askGICoach`.
public struct PassioGICoachRun {

    public let executionId: String

    public let chainId: String?

    public let status: PassioNutritionAISDK.PassioChainStatus

    /// Set when `status == .failed`.
    public let error: String?

    /// Tokens billed for the run, once it has finished.
    public let billedTokens: Int?

    /// Present once `status == .completed`. `nil` if the run completed without an answer (not an error).
    public let response: PassioNutritionAISDK.PassioGICoachResponse?

    /// The raw per-node chain output.
    public let rawNodeResults: [String : Any]?

    /// The request id of the `startGICoach` call. Use it for feedback on the answer.
    public var startRequestId: String? { get }
}

/// A section of the answer. Request a subset with `PassioGICoachRequest.responseSections`.
public enum PassioGICoachSection : String, CaseIterable {

    case shortAnswer

    case longAnswer

    case foodDetails

    case keyPoints

    case practicalTips

    case followUpQuestions

    case sources

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioGICoachSection]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioGICoachSection] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioGICoachSection : Equatable {
}

extension PassioGICoachSection : Hashable {
}

extension PassioGICoachSection : RawRepresentable {
}

public struct PassioGICoachSource {

    public let sourceId: String

    public let recordIds: [String]

    public let title: String

    public let pdfPages: [Int]

    public let url: String?
}

public struct PassioGICoachTip {

    public let id: String

    public let title: String

    public let detail: String

    public let appliesToMealIds: [String]

    public let recordIds: [String]
}

public struct PassioGeneratedMealPlan {

    public let constraints: PassioNutritionAISDK.PassioGeneratedMealPlanConstraints?

    public let shoppingList: [PassioNutritionAISDK.PassioGeneratedMealPlanShoppingItem]

    public let mealPlanDays: [PassioNutritionAISDK.PassioGeneratedMealPlanDay]

    /// The `X-Request-ID` of the response this came from. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

extension PassioGeneratedMealPlan {

    /// Feedback on this plan. `nil` without a request id.
    public func feedback(_ label: PassioNutritionAISDK.PassioFeedbackLabel, itemRef: String? = nil, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback?
}

public struct PassioGeneratedMealPlanConstraints {

    public let constraints: PassioNutritionAISDK.SDKDic?

    public let macros: PassioNutritionAISDK.PassioGeneratedMealPlanMacros
}

public struct PassioGeneratedMealPlanDay {

    public let breakfast: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipe]

    public let lunch: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipe]

    public let dinner: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipe]

    public let snack: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipe]

    public let macros: PassioNutritionAISDK.PassioGeneratedMealPlanMacros
}

public struct PassioGeneratedMealPlanDayPreview {

    public let breakfast: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipePreview]

    public let lunch: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipePreview]

    public let dinner: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipePreview]

    public let snack: [PassioNutritionAISDK.PassioGeneratedMealPlanRecipePreview]
}

public struct PassioGeneratedMealPlanMacros {

    public let calories: Double

    public let protein: Double

    public let fiber: Double

    public let carbs: Double

    public let fat: Double

    public let sugar: Double
}

public struct PassioGeneratedMealPlanPreview {

    public let constraints: PassioNutritionAISDK.PassioGeneratedMealPlanConstraints?

    public let mealPlanDays: [PassioNutritionAISDK.PassioGeneratedMealPlanDayPreview]
}

public struct PassioGeneratedMealPlanRecipe {

    public let name: String?

    public let preparation: String?

    public let macros: PassioNutritionAISDK.PassioGeneratedMealPlanMacros

    public let ingredients: [PassioNutritionAISDK.PassioFoodDataInfo]
}

public struct PassioGeneratedMealPlanRecipePreview {

    public let name: String?

    public let rejected: Bool
}

public struct PassioGeneratedMealPlanShoppingItem {

    public let name: String?

    public let portionQuantity: Double?

    public let portionSize: String?
}

public struct PassioGeneratedRecipe {

    public let title: String

    public let description: String

    public let cuisine: String

    public let mealType: PassioNutritionAISDK.PassioRecipeMealType

    public let servings: Int

    public let prepMinutes: Int?

    public let cookMinutes: Int?

    public let totalMinutes: Int?

    public let difficulty: PassioNutritionAISDK.PassioRecipeDifficulty

    public let ingredients: [PassioNutritionAISDK.PassioRecipeIngredient]

    public let equipment: [String]

    public let steps: [PassioNutritionAISDK.PassioRecipeStep]

    public let tips: [String]

    public let storage: String

    public let allergens: [String]

    public let dietTags: [String]

    public let estimatedNutritionPerServing: PassioNutritionAISDK.PassioNutritionEstimate?

    /// Nutrition summed from the linked Passio foods.
    public let linkedNutrition: PassioNutritionAISDK.PassioLinkedNutrition?
}

/// The result of `fetchGenericFoodRating`.
public struct PassioGenericFoodRating {

    /// The API doesn't document the scale yet.
    public let rating: Int

    /// How the rating was reached.
    public let chainOfThought: String

    public var requestId: String? { get }
}

/// Estimated glycemic index (GI) and glycemic load (GL) ranges for one ingredient.
public struct PassioGlycemicEstimate {

    public let name: String

    public let giLow: Double

    public let giHigh: Double

    public let glLow: Double

    public let glHigh: Double

    /// 0–1.
    public let confidence: Double

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

/// A shopping list line rewritten the way a person would buy it,
/// e.g. "cooked rice, 300 g" becomes "long-grain white rice, 1 lb".
public struct PassioHumanizedShoppingItem {

    /// The name that was sent.
    public let name: String

    /// The name to show on the list.
    public let shoppingName: String

    public let quantity: Double

    public let unit: String

    /// Whether the quantity was converted from a cooked to a raw amount.
    public let cookingStateAdjusted: Bool

    public let notes: String?
}

/// The result of `humanizeShoppingList`.
public struct PassioHumanizedShoppingList {

    public let items: [PassioNutritionAISDK.PassioHumanizedShoppingItem]

    public var requestId: String? { get }
}

/// PassioID (typealias String) is used throughout the SDK, food and other objects are identified by PassioID. All attributes (names, nutrition etc..) are referred by PassioID.
public typealias PassioID = String

public struct PassioIDAndName : Codable {

    public let passioID: PassioNutritionAISDK.PassioID

    public let name: String

    public init(passioID: PassioNutritionAISDK.PassioID, name: String)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// PassioIDAttributes contains all the attributes for a PassioID.
public struct PassioIDAttributes : Equatable, Codable {

    public var passioID: PassioNutritionAISDK.PassioID { get }

    public var name: String { get }

    public var entityType: PassioNutritionAISDK.PassioIDEntityType { get }

    public var parents: [PassioNutritionAISDK.PassioAlternative]? { get }

    public var children: [PassioNutritionAISDK.PassioAlternative]? { get }

    public var siblings: [PassioNutritionAISDK.PassioAlternative]? { get }

    public var passioFoodItemData: PassioNutritionAISDK.PassioFoodItemData? { get }

    public var recipe: PassioNutritionAISDK.PassioFoodRecipe? { get }

    public var isOpenFood: Bool { get }

    public var confusionAlternatives: [PassioNutritionAISDK.PassioID]? { get }

    public var invisibleIngredients: [PassioNutritionAISDK.PassioID]? { get }

    public init(passioID: PassioNutritionAISDK.PassioID, name: String, foodItemDataForDefault: PassioNutritionAISDK.PassioFoodItemData?, entityType: PassioNutritionAISDK.PassioIDEntityType = .barcode)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioIDAttributes, b: PassioNutritionAISDK.PassioIDAttributes) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// PassioIDEntityType is The entity Type of the PassioID Attributes.
public enum PassioIDEntityType : String, CaseIterable, Codable {

    case group

    case item

    case recipe

    case barcode

    case packagedFoodCode

    case favorite

    case nutritionFacts

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioIDEntityType]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioIDEntityType] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioIDEntityType : Equatable {
}

extension PassioIDEntityType : Hashable {
}

extension PassioIDEntityType : RawRepresentable {
}

public enum PassioImageResolution {

    case res_512

    case res_1080

    case full

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioImageResolution, b: PassioNutritionAISDK.PassioImageResolution) -> Bool

    /// Hashes the essential components of this value by feeding them into the
    /// given hasher.
    ///
    /// Implement this method to conform to the `Hashable` protocol. The
    /// components used for hashing must be the same as the components compared
    /// in your type's `==` operator implementation. Call `hasher.combine(_:)`
    /// with each of these components.
    ///
    /// - Important: In your implementation of `hash(into:)`,
    ///   don't call `finalize()` on the `hasher` instance provided,
    ///   or replace it with a different instance.
    ///   Doing so may become a compile-time error in the future.
    ///
    /// - Parameter hasher: The hasher to use when combining the components
    ///   of this instance.
    public func hash(into hasher: inout Hasher)

    /// The hash value.
    ///
    /// Hash values are not guaranteed to be equal across different executions of
    /// your program. Do not save hash values to use during a future execution.
    ///
    /// - Important: `hashValue` is deprecated as a `Hashable` requirement. To
    ///   conform to `Hashable`, implement the `hash(into:)` requirement instead.
    ///   The compiler provides an implementation for `hashValue` for you.
    public var hashValue: Int { get }
}

extension PassioImageResolution : Equatable {
}

extension PassioImageResolution : Hashable {
}

public struct PassioIngredient : Codable {

    public let id: String

    public let name: String

    public let iconId: String

    public var amount: PassioNutritionAISDK.PassioFoodAmount

    public var referenceNutrients: PassioNutritionAISDK.PassioNutrients

    public var metadata: PassioNutritionAISDK.PassioFoodMetadata

    public let refCode: String

    public let tags: [String]?

    public init(id: String, name: String, iconId: String, amount: PassioNutritionAISDK.PassioFoodAmount, referenceNutrients: PassioNutritionAISDK.PassioNutrients, metadata: PassioNutritionAISDK.PassioFoodMetadata, refCode: String, tags: [String]?)

    public func nutrients(weight: Measurement<UnitMass>) -> PassioNutritionAISDK.PassioNutrients

    public func weight() -> Measurement<UnitMass>

    public mutating func setFoodIngredientServing(unit: String, quantity: Double) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// One ingredient to match to foods with `linkIngredients`. Only `ingredientName` is required;
/// the other fields narrow the match (they're the fields `extractIngredients` produces).
public struct PassioIngredientQuery : Codable, Equatable {

    public var ingredientName: String

    public var portionSize: String?

    public var portionQuantity: Double?

    public var weightGrams: Double?

    public var weightIsExplicit: Bool?

    public var mealName: String?

    public var componentName: String?

    public var childOf: String?

    public var barcode: String?

    public var packageType: String?

    public var scanType: String?

    public var brandName: String?

    public var isBrandOnly: Bool?

    public var isSpecificBrandedProduct: Bool?

    public var isUnknownBrand: Bool?

    public var isSupplement: Bool?

    public var isSeveralFoodsCombined: Bool?

    public var isRecipe: Bool?

    public var isSingleIngredient: Bool?

    public var correctedTerm: String?

    public var canonicalQuery: String?

    public var descriptors: [String]?

    public var preparationMethods: [String]?

    public var cutsOrParts: [String]?

    public var potentialBrands: [String]?

    public var alternateNames: [String]?

    public var semanticBrand: String?

    public var preferBranded: Bool?

    public var preferRecipes: Bool?

    public var preferGeneric: Bool?

    public var preferIngredients: Bool?

    public var dietaryTags: [String]?

    public var baseFood: String?

    public init(ingredientName: String, portionSize: String? = nil, portionQuantity: Double? = nil, weightGrams: Double? = nil, brandName: String? = nil)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioIngredientQuery, b: PassioNutritionAISDK.PassioIngredientQuery) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct PassioIngredientSubstitutesResult {

    public let items: [PassioNutritionAISDK.PassioIngredientSubstitution]

    public let notes: String

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

public struct PassioIngredientSubstitution {

    public let ingredient: String

    public let reason: String

    /// The dish or use, e.g. "brownies".
    public let context: String

    public let substitutes: [PassioNutritionAISDK.PassioSubstitute]

    /// Swaps that don't work here, with the reason.
    public let avoid: [String]
}

public struct PassioIngredientSwap {

    /// What it was, or "none" for an added ingredient.
    public let original: String

    /// What it is now, or "removed".
    public let replacement: String

    public let reason: String

    /// E.g. "-140 kcal, -9 g saturated fat" per serving.
    public let impact: String
}

/// Input for the kitchen and health tools (`recipeFromPantry`, `recreateDish`, `makeoverRecipe`,
/// `findIngredientSubstitutes`, `coachMenu`, `checkFoodForConditions`, `reviewDay`).
/// Send text and/or one kind of media, plus the details the tool uses. At least one input is required.
public struct PassioKitchenInput {

    /// What the user typed, or a transcript.
    public var text: String?

    public var media: PassioNutritionAISDK.PassioKitchenMedia?

    /// Extra instructions from your app or the user.
    public var message: String?

    /// `recipeFromPantry` and `recreateDish`: make this meal (one of the returned alternates).
    public var selectedMeal: String?

    /// `recipeFromPantry`: what the user has (e.g. the earlier `detectedIngredients` names, so media
    /// needn't be re-sent). `findIngredientSubstitutes`: the ingredients to replace.
    public var ingredients: [String]?

    /// `makeoverRecipe`: e.g. "high protein", "lower sodium", "vegan".
    public var goal: String?

    /// `checkFoodForConditions`: e.g. "type 2 diabetes", "GERD".
    public var conditions: [String]?

    public var preferences: PassioNutritionAISDK.PassioKitchenPreferences?

    /// `reviewDay`: the day's logged foods, in any JSON shape.
    public var dayLog: [String : Any]?

    public init(text: String? = nil, media: PassioNutritionAISDK.PassioKitchenMedia? = nil, message: String? = nil, selectedMeal: String? = nil, ingredients: [String]? = nil, goal: String? = nil, conditions: [String]? = nil, preferences: PassioNutritionAISDK.PassioKitchenPreferences? = nil, dayLog: [String : Any]? = nil)
}

/// One kind of media per request, 25 MB in total.
public enum PassioKitchenMedia {

    /// Up to 4 photos (e.g. fridge, pantry and counter). Resized and sent as JPEG.
    case images([UIImage])

    /// Up to 4 https image URLs.
    case imageUrls([String])

    /// A local video file. Not accepted by `findIngredientSubstitutes` or `reviewDay`.
    case video(URL)

    /// A local audio file (m4a, mp3, wav, aac, ogg, flac, webm).
    case audio(URL)
}

public struct PassioKitchenPreferences {

    public var likes: [String]?

    public var dislikes: [String]?

    public var diet: [String]?

    public var allergies: [String]?

    public var conditions: [String]?

    public var goals: [String]?

    public var servings: Int?

    public var maxMinutes: Int?

    public var equipment: [String]?

    public var cuisine: String?

    public var skill: String?

    public var timeOfDay: String?

    public var targets: PassioNutritionAISDK.PassioKitchenTargets?

    public init(likes: [String]? = nil, dislikes: [String]? = nil, diet: [String]? = nil, allergies: [String]? = nil, conditions: [String]? = nil, goals: [String]? = nil, servings: Int? = nil, maxMinutes: Int? = nil, equipment: [String]? = nil, cuisine: String? = nil, skill: String? = nil, timeOfDay: String? = nil, targets: PassioNutritionAISDK.PassioKitchenTargets? = nil)
}

/// Daily targets.
public struct PassioKitchenTargets {

    public var calories: Double?

    public var proteinGrams: Double?

    public var carbsGrams: Double?

    public var fatGrams: Double?

    public var fiberGrams: Double?

    public var sugarGrams: Double?

    public var sodiumMg: Double?

    public init(calories: Double? = nil, proteinGrams: Double? = nil, carbsGrams: Double? = nil, fatGrams: Double? = nil, fiberGrams: Double? = nil, sugarGrams: Double? = nil, sodiumMg: Double? = nil)
}

public struct PassioLinkedNutrition {

    public let total: PassioNutritionAISDK.PassioNutritionEstimate?

    public let perServing: PassioNutritionAISDK.PassioNutritionEstimate?

    /// Ingredients matched to a Passio food.
    public let linkedIngredients: Int

    public let totalIngredients: Int
}

public enum PassioLogAction : String, Codable, CaseIterable {

    case add

    case remove

    case none

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioLogAction]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioLogAction] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioLogAction : Equatable {
}

extension PassioLogAction : Hashable {
}

extension PassioLogAction : RawRepresentable {
}

public struct PassioMealPlan : Codable, Equatable {

    public var mealPlanLabel: String?

    public var mealPlanTitle: String?

    public var carbsTarget: Int? { get }

    public var proteinTarget: Int? { get }

    public var fatTarget: Int? { get }

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioMealPlan, b: PassioNutritionAISDK.PassioMealPlan) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct PassioMealPlanDay {

    public let dayNumber: Int?

    public let macroTarget: [String : Double]?

    public let macroTotals: [String : Double]?

    public let meals: [PassioNutritionAISDK.PassioMealPlanMeal]

    /// The whole day object from the API, including internal fields such as `flat_items`.
    public let raw: [String : Any]
}

public struct PassioMealPlanIngredient {

    public let name: String

    public let weightGrams: Double?

    /// The matched Passio food, missing on some ingredients. Log it with `fetchFoodItemFor(refCode:)`.
    public let food: PassioNutritionAISDK.PassioFoodRef?

    public let macros: [String : Double]?
}

public struct PassioMealPlanItem {

    public var dayNumber: Int?

    public var dayTitle: String?

    public var mealTime: PassioNutritionAISDK.PassioMealTime?

    public var meal: PassioNutritionAISDK.PassioFoodDataInfo?
}

public struct PassioMealPlanMeal {

    /// Absent on family plans. Use `recipeTitle` as the display title.
    public let mealName: String?

    public let recipeTitle: String?

    /// For family plans, starts with how many servings to multiply by.
    public let instructions: String?

    public let ingredients: [PassioNutritionAISDK.PassioMealPlanIngredient]

    public let macroTotals: [String : Double]?
}

public struct PassioMealPlanPdf {

    public let url: String?

    public let filename: String?

    public let skipped: Bool
}

/// What to plan. Counts left `nil` (or 0) are inferred from `userRequest`; counts you set are hard requirements.
public struct PassioMealPlanRequest {

    /// Required, up to 8000 characters. E.g. "3 days, vegetarian, about 140 g protein a day. No mushrooms."
    public var userRequest: String

    /// 0–14.
    public var days: Int?

    /// 0–8 (0–6 for `.family`).
    public var mealsPerDay: Int?

    public var includePdf: Bool?

    /// 0–12. `.family` only.
    public var householdSize: Int?

    /// `.family` only.
    public var adultsOnlyMealsAllowed: Bool?

    /// Any JSON object, stored with the run.
    public var metadata: [String : Any]?

    public init(userRequest: String, days: Int? = nil, mealsPerDay: Int? = nil, includePdf: Bool? = nil, householdSize: Int? = nil, adultsOnlyMealsAllowed: Bool? = nil, metadata: [String : Any]? = nil)
}

public struct PassioMealPlanResult {

    public let days: [PassioNutritionAISDK.PassioMealPlanDay]

    public let constraints: [String : Any]?

    /// Keys such as `calories`, `protein_g`, `carbs_g`, `fat_g`, `fiber_g`.
    public let macroTargets: [String : Double]?

    public let pdf: PassioNutritionAISDK.PassioMealPlanPdf?

    /// Family plans only. The shape isn't documented yet.
    public let household: [String : Any]?

    /// Every ingredient totalled by name on the server. `portionSize` is `"g"` for summed grams or
    /// `"item"` for a use count. Family amounts are per person.
    public let shoppingList: [PassioNutritionAISDK.PassioShoppingItem]
}

/// One run of a meal plan generator, as returned by `startMealPlan` and each poll.
public struct PassioMealPlanRun {

    public let executionId: String

    public let chainId: String?

    public let status: PassioNutritionAISDK.PassioChainStatus

    /// Set when `status == .failed`.
    public let error: String?

    /// Tokens billed for the run, once it has finished.
    public let billedTokens: Int?

    /// Present once `status == .completed`. `nil` if the run completed without a plan.
    public let mealPlan: PassioNutritionAISDK.PassioMealPlanResult?

    /// The raw per-node chain output.
    public let rawNodeResults: [String : Any]?

    /// The request id of the `startMealPlan` call. Use it for feedback on the plan.
    public var startRequestId: String? { get }
}

/// Meal plan generator. The raw values are the API route slugs.
public enum PassioMealPlanType : String, CaseIterable {

    case fast

    case macroTuned

    case budget

    case athletic

    /// Plans for a household. The only type that accepts `householdSize` and `adultsOnlyMealsAllowed`.
    case family

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioMealPlanType]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioMealPlanType] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioMealPlanType : Equatable {
}

extension PassioMealPlanType : Hashable {
}

extension PassioMealPlanType : RawRepresentable {
}

public enum PassioMealTime : String, Codable {

    case breakfast

    case lunch

    case dinner

    case snack

    public static func currentMealTime() -> PassioNutritionAISDK.PassioMealTime

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioMealTime : Equatable {
}

extension PassioMealTime : Hashable {
}

extension PassioMealTime : RawRepresentable {
}

public struct PassioMenuAvoid {

    public let name: String

    public let reason: String
}

public struct PassioMenuCoachResult {

    public let restaurant: String

    public let menuItemsRead: Int

    public let picks: [PassioNutritionAISDK.PassioMenuPick]

    public let avoid: [PassioNutritionAISDK.PassioMenuAvoid]

    public let generalTips: [String]

    public let notes: String

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

public struct PassioMenuPick {

    public let rank: Int

    public let name: String

    public let section: String

    public let why: String

    public let orderTips: [String]

    public let estimatedNutrition: PassioNutritionAISDK.PassioNutritionEstimate?

    /// 0–100
    public let fitScore: Int

    public let tags: [String]
}

public struct PassioMetadata : Codable {

    public var labelMetadata: [PassioNutritionAISDK.PassioID : PassioNutritionAISDK.LabelMetaData]? { get }

    public let architecture: PassioNutritionAISDK.EnsembleArchitecture?

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public class PassioMetadataService {

    public var passioMetadata: PassioNutritionAISDK.PassioMetadata? { get }

    public var getModelNames: [String]? { get }

    public var getlabelIcons: [PassioNutritionAISDK.PassioID : PassioNutritionAISDK.PassioID]? { get }

    public init(metatadataURL: URL? = nil)

    public func getPassioIDs(byModelName: String) -> [PassioNutritionAISDK.PassioID]?

    public func getLabel(passioID: PassioNutritionAISDK.PassioID, languageCode: String = "en") -> String?

    @objc deinit
}

/// PassioMode will report the mode the SDK is currently in.
public enum PassioMode : Codable {

    case notReady

    case isBeingConfigured

    case isDownloadingModels

    case isReadyForDetection

    case failedToConfigure

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioMode, b: PassioNutritionAISDK.PassioMode) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Hashes the essential components of this value by feeding them into the
    /// given hasher.
    ///
    /// Implement this method to conform to the `Hashable` protocol. The
    /// components used for hashing must be the same as the components compared
    /// in your type's `==` operator implementation. Call `hasher.combine(_:)`
    /// with each of these components.
    ///
    /// - Important: In your implementation of `hash(into:)`,
    ///   don't call `finalize()` on the `hasher` instance provided,
    ///   or replace it with a different instance.
    ///   Doing so may become a compile-time error in the future.
    ///
    /// - Parameter hasher: The hasher to use when combining the components
    ///   of this instance.
    public func hash(into hasher: inout Hasher)

    /// The hash value.
    ///
    /// Hash values are not guaranteed to be equal across different executions of
    /// your program. Do not save hash values to use during a future execution.
    ///
    /// - Important: `hashValue` is deprecated as a `Hashable` requirement. To
    ///   conform to `Hashable`, implement the `hash(into:)` requirement instead.
    ///   The compiler provides an implementation for `hashValue` for you.
    public var hashValue: Int { get }

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

extension PassioMode : Equatable {
}

extension PassioMode : Hashable {
}

/// Parsed from `X-Model-Deprecated: original=<tag>; replacement=<tag>; sunset=<date>`.
public struct PassioModelDeprecation {

    public let original: String

    public let replacement: String

    public let sunset: String
}

public struct PassioNextMealIdea {

    public let title: String

    public let why: String

    public let keyIngredients: [String]

    public let estimatedNutrition: PassioNutritionAISDK.PassioNutritionEstimate?
}

public struct PassioNutrientFlag {

    public let nutrient: String

    public let status: PassioNutritionAISDK.PassioNutrientStatus

    /// E.g. "62 g of 120 g target".
    public let amount: String

    public let advice: String
}

public enum PassioNutrientStatus : String {

    case low

    case onTrack

    case high

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioNutrientStatus : Equatable {
}

extension PassioNutrientStatus : Hashable {
}

extension PassioNutrientStatus : RawRepresentable {
}

public struct PassioNutrients : Codable, Equatable {

    public let weight: Measurement<UnitMass>

    public var referenceWeight: Measurement<UnitMass>

    public init(weight: Measurement<UnitMass>)

    public init(fat: Measurement<UnitMass>? = nil, satFat: Measurement<UnitMass>? = nil, monounsaturatedFat: Measurement<UnitMass>? = nil, polyunsaturatedFat: Measurement<UnitMass>? = nil, proteins: Measurement<UnitMass>? = nil, carbs: Measurement<UnitMass>? = nil, calories: Measurement<UnitEnergy>? = nil, cholesterol: Measurement<UnitMass>? = nil, sodium: Measurement<UnitMass>? = nil, fibers: Measurement<UnitMass>? = nil, transFat: Measurement<UnitMass>? = nil, sugars: Measurement<UnitMass>? = nil, sugarsAdded: Measurement<UnitMass>? = nil, alcohol: Measurement<UnitMass>? = nil, iron: Measurement<UnitMass>? = nil, vitaminC: Measurement<UnitMass>? = nil, vitaminA: Double? = nil, vitaminA_RAE: Measurement<UnitMass>? = nil, vitaminD: Measurement<UnitMass>? = nil, vitaminB6: Measurement<UnitMass>? = nil, vitaminB12: Measurement<UnitMass>? = nil, vitaminB12Added: Measurement<UnitMass>? = nil, vitaminE: Measurement<UnitMass>? = nil, vitaminEAdded: Measurement<UnitMass>? = nil, iodine: Measurement<UnitMass>? = nil, calcium: Measurement<UnitMass>? = nil, potassium: Measurement<UnitMass>? = nil, magnesium: Measurement<UnitMass>? = nil, phosphorus: Measurement<UnitMass>? = nil, sugarAlcohol: Measurement<UnitMass>? = nil, zinc: Measurement<UnitMass>? = nil, selenium: Measurement<UnitMass>? = nil, folicAcid: Measurement<UnitMass>? = nil, chromium: Measurement<UnitMass>? = nil, vitaminKPhylloquinone: Measurement<UnitMass>? = nil, vitaminKMenaquinone4: Measurement<UnitMass>? = nil, vitaminKDihydrophylloquinone: Measurement<UnitMass>? = nil, weight: Measurement<UnitMass> = Measurement<UnitMass>(value: 100.0, unit: .grams))

    public init(referenceNutrients: PassioNutritionAISDK.PassioNutrients, weight: Measurement<UnitMass> = Measurement<UnitMass>(value: 100.0, unit: .grams))

    public init(ingredientsData: [(PassioNutritionAISDK.PassioNutrients, Double)], weight: Measurement<UnitMass>)

    public func fat() -> Measurement<UnitMass>?

    public func calories() -> Measurement<UnitEnergy>?

    public func protein() -> Measurement<UnitMass>?

    public func carbs() -> Measurement<UnitMass>?

    public func satFat() -> Measurement<UnitMass>?

    public func monounsaturatedFat() -> Measurement<UnitMass>?

    public func polyunsaturatedFat() -> Measurement<UnitMass>?

    public func cholesterol() -> Measurement<UnitMass>?

    public func sodium() -> Measurement<UnitMass>?

    public func fibers() -> Measurement<UnitMass>?

    public func transFat() -> Measurement<UnitMass>?

    public func sugars() -> Measurement<UnitMass>?

    public func sugarsAdded() -> Measurement<UnitMass>?

    public func alcohol() -> Measurement<UnitMass>?

    public func iron() -> Measurement<UnitMass>?

    public func vitaminC() -> Measurement<UnitMass>?

    public func vitaminA() -> Double?

    public func vitaminA_RAE() -> Measurement<UnitMass>?

    public func vitaminD() -> Measurement<UnitMass>?

    public func vitaminB6() -> Measurement<UnitMass>?

    public func vitaminB12() -> Measurement<UnitMass>?

    public func vitaminB12Added() -> Measurement<UnitMass>?

    public func vitaminE() -> Measurement<UnitMass>?

    public func vitaminEAdded() -> Measurement<UnitMass>?

    public func iodine() -> Measurement<UnitMass>?

    public func calcium() -> Measurement<UnitMass>?

    public func potassium() -> Measurement<UnitMass>?

    public func magnesium() -> Measurement<UnitMass>?

    public func phosphorus() -> Measurement<UnitMass>?

    public func sugarAlcohol() -> Measurement<UnitMass>?

    public func zinc() -> Measurement<UnitMass>?

    public func selenium() -> Measurement<UnitMass>?

    public func folicAcid() -> Measurement<UnitMass>?

    public func chromium() -> Measurement<UnitMass>?

    public func vitaminKPhylloquinone() -> Measurement<UnitMass>?

    public func vitaminKMenaquinone4() -> Measurement<UnitMass>?

    public func vitaminKDihydrophylloquinone() -> Measurement<UnitMass>?

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioNutrients, b: PassioNutritionAISDK.PassioNutrients) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// Passio SDK - Copyright © 2024 Passio Inc. All rights reserved.
public class PassioNutritionAI {

    final public let filesVersion: Int

    /// Update Core SDK version by pressing cntrl + commad + version below
    public var version: String { get }

    /// Shared Instance
    public class var shared: PassioNutritionAISDK.PassioNutritionAI { get }

    /// The SDK will request Compressed file the default is set to "true" (faster download/slower processing). If set to "false" the SDK will request none-compressed files (slower download/faster processing.
    public var requestCompressedFiles: Bool

    /// Get the ``PassioStatus`` directly or implement the ``PassioStatusDelegate`` for updates.
    public var status: PassioNutritionAISDK.PassioStatus { get }

    /// Delegate to track ``PassioStatus`` changes. You will get the same status via the configure function.
    weak public var statusDelegate: (any PassioNutritionAISDK.PassioStatusDelegate)?

    /// Delegate to track account usage updates (``PassioTokenBudget``). Used to monitor total monthly
    /// tokens, used tokens and how many tokens the last request used.
    weak public var accountDelegate: (any PassioNutritionAISDK.PassioAccountDelegate)?

    /// Available frames per seconds. The default set for two (2) fps.
    public enum FramesPerSecond : Int32 {

        case one

        case two

        case three

        case four

        case max

        /// Creates a new instance with the specified raw value.
        ///
        /// If there is no value of the type that corresponds with the specified raw
        /// value, this initializer returns `nil`. For example:
        ///
        ///     enum PaperSize: String {
        ///         case A4, A5, Letter, Legal
        ///     }
        ///
        ///     print(PaperSize(rawValue: "Legal"))
        ///     // Prints "Optional(PaperSize.Legal)"
        ///
        ///     print(PaperSize(rawValue: "Tabloid"))
        ///     // Prints "nil"
        ///
        /// - Parameter rawValue: The raw value to use for the new instance.
        public init?(rawValue: Int32)

        /// The raw type that can be used to represent all values of the conforming
        /// type.
        ///
        /// Every distinct value of the conforming type has a corresponding unique
        /// value of the `RawValue` type, but there may be values of the `RawValue`
        /// type that don't have a corresponding value of the conforming type.
        public typealias RawValue = Int32

        /// The corresponding value of the raw type.
        ///
        /// A new instance initialized with `rawValue` will be equivalent to this
        /// instance. For example:
        ///
        ///     enum PaperSize: String {
        ///         case A4, A5, Letter, Legal
        ///     }
        ///
        ///     let selectedSize = PaperSize.Letter
        ///     print(selectedSize.rawValue)
        ///     // Prints "Letter"
        ///
        ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
        ///     // Prints "true"
        public var rawValue: Int32 { get }
    }

    /// Call this API to configure the SDK
    /// - Parameters:
    ///   - passioConfiguration: ``PassioConfiguration``, Your desired configuration, which must include your developer key
    ///   - completion: ``PassioStatus``, Receive back the status of the SDK
    public func configure(passioConfiguration: PassioNutritionAISDK.PassioConfiguration, completion: @escaping (PassioNutritionAISDK.PassioStatus) -> Void)

    /// Shut down the Passio SDK and release all resources
    public func shutDownPassioSDK()

    /// Use this function to detect barcodes by pointing the camera at a barcode
    /// - Parameters:
    ///   - recognitionDelegate: ``BarcodeRecognitionDelegate``, Add self to implement the BarcodeRecognitionDelegate
    ///   - completion: If success, it will return array of `BarcodeCandidate` objects
    public func startBarcodeScanning(recognitionDelegate: any PassioNutritionAISDK.BarcodeRecognitionDelegate, completion: @escaping (Bool) -> Void)

    /// Use this function to stop barcode detection.
    public func stopBarcodeScanning()

    /// Detect barcodes "BarcodeCandidate" in an image
    /// - Parameter image: Image for the detection
    /// - Parameter completion: Receives back Array of ``BarcodeCandidate`` for that image
    public func detectBarcodesIn(image: UIImage, completion: @escaping ([any PassioNutritionAISDK.BarcodeCandidate]) -> Void)

    /// List all food enabled for weight estimations
    /// - Returns: Array of ``PassioID``
    public func listFoodEnabledForAmountEstimation() -> [PassioNutritionAISDK.PassioID]

    public func isWeightEstimateAvailableFor(passioID: PassioNutritionAISDK.PassioID) -> Bool

    /// use getPreviewLayer if you don't plan to rotate the PreviewLayer.
    /// - Returns: ``AVCaptureVideoPreviewLayer``
    public func getPreviewLayer() -> AVCaptureVideoPreviewLayer?

    /// use getPreviewLayerWithGravity if you plan to rotate the PreviewLayer.
    /// - Returns: ``AVCaptureVideoPreviewLayer``
    public func getPreviewLayerWithGravity(sessionPreset: AVCaptureSession.Preset = .hd1920x1080, videoGravity: AVLayerVideoGravity = .resizeAspectFill, capturingDeviceType: PassioNutritionAISDK.CapturingDeviceType = .defaultCapturing()) -> AVCaptureVideoPreviewLayer?

    /// Use getPreviewLayer if you don't plan to rotate the PreviewLayer.
    /// - Returns: ``AVCaptureVideoPreviewLayer``
    public func getPreviewLayerForFrontCamera() -> AVCaptureVideoPreviewLayer?

    /// - Returns: ``AVCaptureVideoPreviewLayer``
    public func getPreviewLayerWithGravityView(sessionPreset: AVCaptureSession.Preset = .hd1920x1080, videoGravity: AVLayerVideoGravity = .resizeAspectFill, capturingDeviceType: PassioNutritionAISDK.CapturingDeviceType = .defaultCapturing(), tapToFocusEnabled: Bool = false) -> PassioNutritionAISDK.AVCaptureViedeoPreviewView?

    /// Don't call this function if you need to use the Passio layer again. Only call this function to set the PassioSDK Preview layer to nil
    /// This stops the shared camera globally. When moving a preview between views,
    /// call only if the preview's superlayer still belongs to the departing view.
    public func removeVideoLayer()

    /// Use this function if you want to change zoom level of SDK's camera
    ///  - Parameter level: Level of zoom
    public func setCamera(toVideoZoomFactor: CGFloat)

    /// Use this property to get Min and Max available``VideoZoomFactor`` for camera
    public var getMinMaxCameraZoomLevel: (minLevel: CGFloat?, maxLevel: CGFloat?) { get }

    /// Use this function if you want to allow user to change focus of SDK's camera manually
    /// - Parameter pointOfInterest: Focus point of interest
    public func setTapToFocus(pointOfInterest: CGPoint)

    /// Use this function to get the bounding box relative to the previewLayerBonds
    /// - Parameter boundingBox: The bounding box from the delegate
    /// - Parameter preview: The preview layer bounding box
    public func transformCGRectForm(boundingBox: CGRect, toRect: CGRect) -> CGRect

    /// Use this call to add personalizedAlternative to a Passio ID
    /// - Parameter personalizedAlternative:
    public func addToPersonalization(visualCadidate: any PassioNutritionAISDK.DetectedCandidate, alternative: any PassioNutritionAISDK.DetectedCandidate)

    /// Clean records for one PassioID
    /// - Parameter passioID: PassioID
    public func cleanPersonalizationForVisual(passioID: PassioNutritionAISDK.PassioID)

    /// Clean all records
    public func cleanAllPersonalization()

    /// Lookup fetchFoodItemFor from PassioID
    /// - Parameter ``PassioID``
    /// - Returns: ``PassioFoodItem``
    public func fetchFoodItemFor(passioID: PassioNutritionAISDK.PassioID, completion: @escaping (PassioNutritionAISDK.PassioFoodItem?) -> Void)

    /// Lookup fetchFoodItem from RefCode
    /// - Parameters:
    ///   - refCode: Pass refCode as a String
    ///   - completion: ``PassioFoodItem``
    public func fetchFoodItemFor(refCode: String, completion: @escaping (PassioNutritionAISDK.PassioFoodItem?) -> Void)

    /// Lookup fetchFoodItem from RefCode
    /// - Parameters:
    ///   - refCode: Pass refCode as a String
    ///   - completion: JSON string containing all the nutrients
    public func fetchNutrientJSON(refCode: String, completion: @escaping (String?) -> Void)

    /// Advanced search for food will return a list of alternate search and search result
    /// - Parameters:
    ///   - byText: User typed text
    ///   - completion: ``SearchResponse``, which containts list of alternate search and its results
    ///
    /// Feedback: `click` / `logged` (`refCode`), on `PassioFoodDataInfo.requestId`.
    public func searchForFood(byText: String, completion: @escaping (PassioNutritionAISDK.SearchResponse?) -> Void)

    /// Search for food semantic will return a list of alternate search and search result
    /// - Parameters:
    ///   - byText: User typed text
    ///   - completion: ``SearchResponse``, which containts list of alternate search and its results
    /// Feedback: `click` / `logged` (`refCode`), on `PassioFoodDataInfo.requestId`.
    public func searchForFoodSemantic(searchTerm: String, completion: @escaping (PassioNutritionAISDK.SearchResponse?) -> Void)

    /// Like the overload without options, with per-request AI options.
    public func searchForFoodSemantic(searchTerm: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping (PassioNutritionAISDK.SearchResponse?) -> Void)

    /// Fetch ``PassioFoodItem`` for given ``PassioFoodDataInfo`` and servingQuantity and servingUnit.
    /// - Parameters:
    ///   - foodDataInfo: ``PassioFoodDataInfo``
    ///   - servingQuantity: Pass servingQuantity to set in ``PassioFoodItem``
    ///   - servingUnit: Pass servingUnit to set in ``PassioFoodItem``
    ///   - completion: ``PassioFoodItem``
    public func fetchFoodItemFor(foodDataInfo: PassioNutritionAISDK.PassioFoodDataInfo, servingQuantity: Double? = nil, servingUnit: String? = nil, completion: @escaping (PassioNutritionAISDK.PassioFoodItem?) -> Void)

    /// Get suggestions for particular meal time.
    /// - Parameters:
    ///   - mealTime: ``PassioMealTime`` (.breakfast, .lunch, .dinner, .snack)
    ///   - completion: [``PassioFoodDataInfo``]
    public func fetchSuggestions(mealTime: PassioNutritionAISDK.PassioMealTime, completion: @escaping ([PassioNutritionAISDK.PassioFoodDataInfo]) -> Void)

    /// Get list of all meal plans.
    /// - Parameters:
    ///   - completion: [``PassioMealPlan``]
    public func fetchMealPlans(completion: @escaping ([PassioNutritionAISDK.PassioMealPlan]) -> Void)

    /// Fetch meal plan for the day
    /// - Parameters:
    ///   - mealPlanLabel: type of mealPlan
    ///   - day: for which day meal plan is needed
    ///   - completion: [``PassioMealPlanItem``]
    public func fetchMealPlanForDay(mealPlanLabel: String, day: Int, completion: @escaping ([PassioNutritionAISDK.PassioMealPlanItem]) -> Void)

    /// Fetch from Passio web-service the PassioFoodItem for a productCode
    /// - Parameter barcode: Product code
    /// - Parameter completion: ``PassioFoodItem``
    public func fetchFoodItemFor(productCode: String, completion: @escaping (PassioNutritionAISDK.PassioFoodItem?) -> Void)

    /// Fetch PassioFoodItem for a v2 PassioID
    /// - Parameter passioID: PassioID
    /// - Parameter completion: Receive a closure with optional ``PassioFoodItem``
    public func fetchFoodItemLegacy(from passioID: PassioNutritionAISDK.PassioID, completion: @escaping (PassioNutritionAISDK.PassioFoodItem?) -> Void)

    /// This function replaces 'lookupIconFor'. You will receive the placeHolderIcon and an optional icon.  If the icons is nil you can use the asynchronous function to "fetchIconFor" the icons from the web.
    /// - Parameters:
    ///   - passioID: PassioID
    ///   - size: ``IconSize`` (.px90, .px180 or .px360) where .px90 is the default
    ///   - entityType: ``PassioIDEntityType`` to return the right placeholder.
    /// - Returns: UIImage and a UIImage?  You will receive the placeHolderIcon and an optional icon.  If the icons is nil you can use the asynchronous function to "fetchIconFor" the icons from the web.
    public func lookupIconsFor(passioID: PassioNutritionAISDK.PassioID, size: PassioNutritionAISDK.IconSize = IconSize.px90, entityType: PassioNutritionAISDK.PassioIDEntityType = .item) -> (placeHolderIcon: UIImage, icon: UIImage?)

    /// Fetch icons from the web.
    /// - Parameters:
    ///   - passioID: ``PassioID``
    ///   - size: ``IconSize`` (.px90, .px180 or .px360) where .px90 is the default
    ///   - completion: UIImage? rerpesenting food Icon.
    public func fetchIconFor(passioID: PassioNutritionAISDK.PassioID, size: PassioNutritionAISDK.IconSize = IconSize.px90, completion: @escaping (UIImage?) -> Void)

    /// Get the icon URL
    /// - Parameters:
    ///   - passioID: passioID
    ///   - size: IconSize (.px90, .px180 or .px360) where .px90 is the default
    /// - Returns: Optional URL
    public func iconURLFor(passioID: PassioNutritionAISDK.PassioID, size: PassioNutritionAISDK.IconSize = IconSize.px90) -> URL?

    /// Fetch the tags from the ref code
    /// - Parameters:
    ///   - refCode: Reference code of food item
    ///   - completion: Tag as a list of strings
    public func fetchTagsFor(refCode: String, completion: @escaping ([String]?) -> Void)

    /// Fetch the list of nutrients with their inflammatory score
    /// - Parameters:
    ///   - refCode: Reference code of food item
    ///   - completion: List of `InflammatoryEffectData` objects
    public func fetchInflammatoryEffectData(refCode: String, completion: @escaping ([PassioNutritionAISDK.InflammatoryEffectData]?) -> Void)

    /// Beta feature: Passio recommends not to change this value. The default is .cpuAndGPU
    @available(iOS 15.0, *)
    public func setMLComputeUnits(units: MLComputeUnits)

    /// Use this method to fetch ``PassioSpeechRecognitionModel`` using speech
    /// - Parameters:
    ///   - text: Text for recognizing food logging actions
    ///   - completion: Array of ``PassioSpeechRecognitionModel``
    ///
    /// Feedback: `accepted` / `edited` (food name, `note` = what it became) / `rejected`, on `PassioSpeechRecognitionModel.requestId`.
    public func recognizeSpeechRemote(from text: String, completion: @escaping ([PassioNutritionAISDK.PassioSpeechRecognitionModel]) -> Void)

    /// Like the overload without options, with per-request AI options.
    public func recognizeSpeechRemote(from text: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping ([PassioNutritionAISDK.PassioSpeechRecognitionModel]) -> Void)

    /// This method groups a list of `PassioFoodItem` into recipes
    /// - Parameters:
    ///   - text: Text for recognizing food logging actions
    ///   - completion: ``PassioRecognitionResult`` with array of ``PassioRecognitionItem``
    ///
    /// Feedback: `accepted` / `edited` (food name, `note` = what it became) / `rejected`, using the request id from `PassioAccountDelegate.responseReceived(metadata:)`.
    public func recognizeSpeechRemoteWithGrouping(text: String, completion: @escaping (Result<PassioNutritionAISDK.PassioRecognitionResult, any Error>) -> Void)

    /// Like the overload without options, with per-request AI options.
    public func recognizeSpeechRemoteWithGrouping(text: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping (Result<PassioNutritionAISDK.PassioRecognitionResult, any Error>) -> Void)

    /// Use this method to retrieve ``PassioAdvisorFoodInfo`` by providing an image.
    /// You can provide any image, including those of regular food, barcodes, or
    /// nutrition facts printed on a product, to obtain the corresponding ``PassioAdvisorFoodInfo``
    /// - Parameters:
    ///   - image: UIImage for recognizing Food, Barcodes or Nutrition Facts
    ///   - resolution: Image resoultion for detection. Default Image resoultion is 512, see ``PassioImageResolution`` for more options.
    ///   - completion: Returns Array of ``PassioAdvisorFoodInfo`` if any or empty array if unable to recognize food in image
    ///
    /// Feedback: `accepted` / `edited` (food name, `note` = what it became) / `rejected`, on `PassioAdvisorFoodInfo.requestId`.
    public func recognizeImageRemote(image: UIImage, resolution: PassioNutritionAISDK.PassioImageResolution = .res_512, message: String? = nil, completion: @escaping ([PassioNutritionAISDK.PassioAdvisorFoodInfo]) -> Void)

    /// Like the overload without options, with per-request AI options.
    public func recognizeImageRemote(image: UIImage, resolution: PassioNutritionAISDK.PassioImageResolution = .res_512, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping ([PassioNutritionAISDK.PassioAdvisorFoodInfo]) -> Void)

    /// This method groups a list of `PassioFoodItem` into recipes
    /// - Parameters:
    ///   - image: UIImage for recognizing Food, Barcodes or Nutrition Facts
    ///   - resolution: Image resoultion for detection. Default Image resoultion is 512, see ``PassioImageResolution`` for more options.
    ///   - completion: ``PassioRecognitionResult`` with array of ``PassioRecognitionItem``
    ///
    /// Feedback: `accepted` / `edited` (food name, `note` = what it became) / `rejected`, using the request id from `PassioAccountDelegate.responseReceived(metadata:)`.
    public func recognizeImageRemoteWithGrouping(image: UIImage, resolution: PassioNutritionAISDK.PassioImageResolution = .res_512, message: String? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioRecognitionResult, any Error>) -> Void)

    /// Like the overload without options, with per-request AI options.
    public func recognizeImageRemoteWithGrouping(image: UIImage, resolution: PassioNutritionAISDK.PassioImageResolution = .res_512, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping (Result<PassioNutritionAISDK.PassioRecognitionResult, any Error>) -> Void)

    /// Generates a meal plan for the user based on the provided input
    /// - Parameters:
    ///   - request: The food item or ingredient list to generate a meal plan for
    ///   - completion: ``PassioGeneratedMealPlan``
    ///
    /// Feedback: `saved` / `rejected` (meal `recipeTitle`) / `rejected` / `click` (`affiliate:instacart`), on `PassioGeneratedMealPlan.requestId`.
    @available(*, deprecated, message: "Use `generateMealPlan(type:request:timeout:progress:completion:)` instead. The API retires this route on 2026-11-03.")
    public func generateMealPlan(request: String, completion: @escaping (Result<PassioNutritionAISDK.PassioGeneratedMealPlan, any Error>) -> Void)

    /// Like the overload without options, with per-request AI options.
    @available(*, deprecated, message: "Use `generateMealPlan(type:request:timeout:progress:completion:)` instead. The API retires this route on 2026-11-03.")
    public func generateMealPlan(request: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping (Result<PassioNutritionAISDK.PassioGeneratedMealPlan, any Error>) -> Void)

    /// Generates a meal plan preview for the user based on the provided input
    /// - Parameters:
    ///   - request: The food item or ingredient list to generate a meal plan preview for
    ///   - completion: ``PassioGeneratedMealPlan``
    ///
    /// Feedback: `saved` / `rejected` (meal `recipeTitle`) / `rejected` / `click` (`affiliate:instacart`), on `PassioGeneratedMealPlan.requestId`.
    @available(*, deprecated, message: "Use `generateMealPlan(type:request:timeout:progress:completion:)` instead. The API retires this route on 2026-11-03.")
    public func generateMealPlanPreview(request: String, completion: @escaping (Result<PassioNutritionAISDK.PassioGeneratedMealPlan, any Error>) -> Void)

    /// Like the overload without options, with per-request AI options.
    @available(*, deprecated, message: "Use `generateMealPlan(type:request:timeout:progress:completion:)` instead. The API retires this route on 2026-11-03.")
    public func generateMealPlanPreview(request: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping (Result<PassioNutritionAISDK.PassioGeneratedMealPlan, any Error>) -> Void)

    /// Starts a meal plan run and returns right away, usually with `status == .pending`.
    /// Poll it with `fetchMealPlanRun(executionId:)`, or use `generateMealPlan(type:request:timeout:progress:completion:)`
    /// to wait for it. Needs a unified Passio key. Billed once, when the run finishes.
    /// - Parameters:
    ///   - type: The generator.
    ///   - request: What to plan. Invalid values fail locally with `code == "invalid_input"`.
    ///   - options: Extra query parameters. The route ignores `model`.
    ///   - completion: Called on the main queue. `value.startRequestId` is the id to use for feedback.
    ///
    /// Feedback: `saved` / `rejected` (meal `recipeTitle`) / `rejected` / `click` (`affiliate:instacart`), on the start request id.
    public func startMealPlan(type: PassioNutritionAISDK.PassioMealPlanType, request: PassioNutritionAISDK.PassioMealPlanRequest, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioMealPlanRun>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Fetches the current state of a meal plan run. Save `executionId` to resume after a restart.
    /// `startRequestId` is `nil` on runs fetched this way. Completes on the main queue.
    public func fetchMealPlanRun(executionId: String, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioMealPlanRun>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Starts a meal plan run and polls every 3 seconds until it finishes.
    /// - Parameters:
    ///   - type: The generator.
    ///   - request: What to plan. Invalid values fail locally with `code == "invalid_input"`.
    ///   - timeout: Seconds including startup and polls. A `timeout` error includes the `executionId` if received.
    ///   - progress: Called on the main queue whenever the status changes.
    ///   - completion: Called on the main queue with the completed run. A failed run gives `code == "chain_failed"`;
    ///     cancelling gives `code == "cancelled"`. Network errors and 5xx while polling are retried until the timeout.
    /// - Returns: Call `cancel()` to stop waiting. The run keeps going on the server.
    ///
    /// Feedback: `saved` / `rejected` (meal `recipeTitle`) / `rejected` / `click` (`affiliate:instacart`), on `run.startRequestId`.
    @discardableResult
    public func generateMealPlan(type: PassioNutritionAISDK.PassioMealPlanType, request: PassioNutritionAISDK.PassioMealPlanRequest, timeout: TimeInterval = 600, progress: ((PassioNutritionAISDK.PassioChainStatus) -> Void)? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioMealPlanRun>, PassioNutritionAISDK.PassioAPIError>) -> Void) -> PassioNutritionAISDK.PassioCancellable

    /// Makes one recipe from what the user has: photos of the fridge, pantry or counter, a video, audio, or a typed list.
    /// To make one of `alternateMeals`, call again with `selectedMeal` set to the title and
    /// `ingredients = result.detectedIngredients.map(\.name)`, without media.
    /// Shop for `missingIngredients` with `createAffiliateLink(items: PassioShoppingItem.from(missingIngredients:))`.
    ///
    /// Takes up to a minute or more; the request times out after 90 s. Images are resized and sent as JPEG.
    /// Invalid input (nothing to send, two media kinds, more than 4 images, over 25 MB) fails locally with
    /// `code == "invalid_input"`. Completes on the main queue. An empty result (`recipe == nil` etc.) isn't an error.
    ///
    /// Feedback: `saved` / `click` (alternate title) / `edited` (detected ingredient, `note` = what it was) / `rejected`.
    public func recipeFromPantry(_ input: PassioNutritionAISDK.PassioKitchenInput, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioPantryRecipeResult>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Identifies a dish from a photo, video, audio or text and writes a home version of it.
    /// To make one of `similarDishes`, call again with `selectedMeal` set to the title.
    ///
    /// Takes up to a minute or more; the request times out after 90 s. Images are resized and sent as JPEG.
    /// Invalid input (nothing to send, two media kinds, more than 4 images, over 25 MB) fails locally with
    /// `code == "invalid_input"`. Completes on the main queue. An empty result (`recipe == nil` etc.) isn't an error.
    ///
    /// Feedback: `saved` / `click` (similar dish title) / `edited` (ingredient, `note` = what it was) / `rejected`.
    public func recreateDish(_ input: PassioNutritionAISDK.PassioKitchenInput, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioRecreatedDishResult>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Rewrites a recipe (text, photo, video or audio) for a `goal` such as "high protein" or "lower sodium".
    ///
    /// Takes up to a minute or more; the request times out after 90 s. Images are resized and sent as JPEG.
    /// Invalid input (nothing to send, two media kinds, more than 4 images, over 25 MB) fails locally with
    /// `code == "invalid_input"`. Completes on the main queue. An empty result (`recipe == nil` etc.) isn't an error.
    ///
    /// Feedback: `saved` / `rejected` (the swap's `original`) / `rejected`.
    public func makeoverRecipe(_ input: PassioNutritionAISDK.PassioKitchenInput, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioRecipeMakeoverResult>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Suggests substitutes for `ingredients` (or ingredients named in `text`). Doesn't take video.
    ///
    /// Takes up to a minute or more; the request times out after 90 s. Images are resized and sent as JPEG.
    /// Invalid input (nothing to send, two media kinds, more than 4 images, over 25 MB) fails locally with
    /// `code == "invalid_input"`. Completes on the main queue. An empty result (`recipe == nil` etc.) isn't an error.
    ///
    /// Feedback: `accepted` / `rejected` (substitute name).
    public func findIngredientSubstitutes(_ input: PassioNutritionAISDK.PassioKitchenInput, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioIngredientSubstitutesResult>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Picks the best items from a restaurant menu (photo, video, audio or text) for the user's preferences.
    ///
    /// Takes up to a minute or more; the request times out after 90 s. Images are resized and sent as JPEG.
    /// Invalid input (nothing to send, two media kinds, more than 4 images, over 25 MB) fails locally with
    /// `code == "invalid_input"`. Completes on the main queue. An empty result (`recipe == nil` etc.) isn't an error.
    ///
    /// Feedback: `accepted` (pick name) / `rejected` (`note` = why).
    public func coachMenu(_ input: PassioNutritionAISDK.PassioKitchenInput, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioMenuCoachResult>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Checks how a food or meal fits health `conditions` such as "type 2 diabetes".
    /// Always display `disclaimer` with the verdicts.
    ///
    /// Takes up to a minute or more; the request times out after 90 s. Images are resized and sent as JPEG.
    /// Invalid input (nothing to send, two media kinds, more than 4 images, over 25 MB) fails locally with
    /// `code == "invalid_input"`. Completes on the main queue. An empty result (`recipe == nil` etc.) isn't an error.
    ///
    /// Feedback: `thumbs_up` / `thumbs_down` (condition, `note` = why).
    public func checkFoodForConditions(_ input: PassioNutritionAISDK.PassioKitchenInput, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioFoodConditionCheckResult>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Reviews the day's food (`dayLog`, or text) against the user's targets and suggests next meals. Doesn't take video.
    ///
    /// Takes up to a minute or more; the request times out after 90 s. Images are resized and sent as JPEG.
    /// Invalid input (nothing to send, two media kinds, more than 4 images, over 25 MB) fails locally with
    /// `code == "invalid_input"`. Completes on the main queue. An empty result (`recipe == nil` etc.) isn't an error.
    ///
    /// Feedback: `click` (next meal idea title) / `thumbs_up` / `thumbs_down`.
    public func reviewDay(_ input: PassioNutritionAISDK.PassioKitchenInput, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioDailyReviewResult>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Estimates glycemic index (GI) and glycemic load (GL) ranges for each ingredient in `text`,
    /// e.g. "white rice and lentils".
    ///
    /// `message` adds optional context for the AI, e.g. "it was a small portion".
    /// Empty text fails locally with `code == "invalid_input"`. Completes on the main queue.
    ///
    /// Feedback: `thumbs_up` / `thumbs_down` (`note` = why).
    public func estimateGlycemicIndexLoad(text: String, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<[PassioNutritionAISDK.PassioGlycemicEstimate]>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Rates a generic food described in `text`. The API doesn't document the rating's scale yet.
    ///
    /// `message` adds optional context for the AI, e.g. "it was a small portion".
    /// Empty text fails locally with `code == "invalid_input"`. Completes on the main queue.
    ///
    /// Feedback: `thumbs_up` / `thumbs_down` (`note` = why).
    public func fetchGenericFoodRating(text: String, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioGenericFoodRating>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Rewrites a shopping list (free text) the way a person would buy it, e.g. cooked amounts become raw ones.
    /// Pass the result to `PassioShoppingItem.from(humanized:)` for `createAffiliateLink`.
    ///
    /// `message` adds optional context for the AI, e.g. "shopping in the UK".
    /// Empty text fails locally with `code == "invalid_input"`. Completes on the main queue.
    ///
    /// Feedback: `accepted` / `edited` (item).
    public func humanizeShoppingList(text: String, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioHumanizedShoppingList>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Same as `humanizeShoppingList(text:)` for structured items, e.g. `PassioShoppingItem.from(mealPlan:)`.
    /// `message` adds optional context for the AI, e.g. "shopping in the UK".
    /// The items are sent as JSON. No items with a name fails locally with `code == "invalid_input"`.
    public func humanizeShoppingList(items: [PassioNutritionAISDK.PassioShoppingItem], message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioHumanizedShoppingList>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Extracts the foods in `text` (e.g. "two eggs and a slice of toast") and matches each to a food.
    /// Text without food returns an empty array.
    ///
    /// `message` adds optional context for the AI, e.g. "it was a small portion".
    /// Empty text fails locally with `code == "invalid_input"`. Completes on the main queue.
    ///
    /// Feedback: `accepted` / `edited` (food name, `note` = what it became) / `rejected`.
    public func extractIngredients(text: String, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<[PassioNutritionAISDK.PassioAdvisorFoodInfo]>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Extracts a meal from `text`, grouped into components (e.g. "salad", "dressing").
    ///
    /// `message` adds optional context for the AI, e.g. "it was a small portion".
    /// Empty text fails locally with `code == "invalid_input"`. Completes on the main queue.
    ///
    /// Feedback: `accepted` / `edited` (food name, `note` = what it became) / `rejected`.
    public func extractMeal(text: String, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioExtractedMeal>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Extracts a meal from a photo, grouped into components. Unlike `recognizeImageRemoteWithGrouping`, it
    /// doesn't read barcodes or nutrition labels, and returns search results instead of fetching every food item.
    /// A photo without food returns an empty `mealName` and no components.
    ///
    /// - Parameters:
    ///   - resolution: The image is resized to this before sending. Default `.res_512`.
    ///   - message: Optional context for the AI, e.g. "the drink is unsweetened iced tea".
    ///
    /// Completes on the main queue.
    ///
    /// Feedback: `accepted` / `edited` (food name, `note` = what it became) / `rejected`.
    public func recognizeMealRemote(image: UIImage, resolution: PassioNutritionAISDK.PassioImageResolution = .res_512, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioExtractedMeal>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Asks the nutrition advisor one question, without a conversation thread. Use `NutritionAdvisor` for threads.
    /// The answer may contain markdown.
    ///
    /// `message` adds optional context for the AI, e.g. "I'm vegetarian".
    /// An empty question fails locally with `code == "invalid_input"`. Completes on the main queue.
    ///
    /// Feedback: `thumbs_up` / `thumbs_down` / `copied`.
    public func askNutritionAdvisor(question: String, message: String? = nil, options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<String>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Matches ingredients to foods without an AI call, e.g. ingredients your app already extracted.
    ///
    /// No ingredient with an `ingredientName` fails locally with `code == "invalid_input"`. Completes on the main queue.
    public func linkIngredients(_ ingredients: [PassioNutritionAISDK.PassioIngredientQuery], options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.SearchResponse>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Calls an Easy AI dynamic tool at `POST /sdk/tools/{slug}` and returns the raw JSON response.
    ///
    /// Slugs come from the Easy AI "Platform Routes" registry. Slugs still in testing only answer their testers.
    /// A fixed SDK route with the same name always wins over a slug.
    /// An invalid slug or a `body` that isn't a JSON object fails locally with `code == "invalid_input"`.
    /// Completes on the main queue.
    public func runTool(slug: String, body: [String : Any], options: PassioNutritionAISDK.PassioRequestOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<Data>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Every tag a food can carry, grouped (`category`, `diet_pattern`, `allergen`, `claim`, `keto`, `upf`).
    /// Use the values in the search tag filters. Cached in memory until the next `configure`. Completes on the main queue.
    public func fetchFoodTagCatalog(completion: @escaping (Result<PassioNutritionAISDK.PassioFoodTagCatalog, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Every data-quality concern code that can appear in `PassioFoodDataInfo.concerns`, sorted by code.
    /// Cached in memory until the next `configure`. Completes on the main queue.
    public func fetchConcernCodes(completion: @escaping (Result<[PassioNutritionAISDK.PassioConcernCode], PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Starts a GI coach run: general food and nutrition information for people on GLP-1 medicines,
    /// about a question, a food log, recognized foods, barcodes or meal photos. Poll with `fetchGICoachRun`,
    /// or use `askGICoach` to wait for the answer.
    ///
    /// The server picks the regional knowledge (`request.region`, else the product localization's country, else `na`).
    /// Requires a unified key (403 with `requiresUnifiedKey` otherwise). Invalid input (nothing to ask, more than
    /// 4 images, text over 8000 characters, a body over 1 MB) fails locally with `code == "invalid_input"`.
    /// Completes on the main queue.
    ///
    /// The coach is non-clinical: don't present it as a way to report symptoms. See `PassioGICoachResponse`
    /// for the display rules.
    ///
    /// Feedback: `thumbs_up` / `thumbs_down` / `click` (tip title or follow-up question), on the start request id.
    public func startGICoach(_ request: PassioNutritionAISDK.PassioGICoachRequest, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioGICoachRun>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Fetches the current state of a GI coach run. `startRequestId` is `nil` on runs fetched this way.
    /// Completes on the main queue.
    public func fetchGICoachRun(executionId: String, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioGICoachRun>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Starts a GI coach run and polls every 3 seconds until it finishes.
    /// - Parameters:
    ///   - request: What to ask. Invalid values fail locally with `code == "invalid_input"`.
    ///   - timeout: Seconds including startup and polls. A `timeout` error includes the `executionId` if received.
    ///   - progress: Called on the main queue whenever the status changes.
    ///   - completion: Called on the main queue with the completed run; `run.response` is `nil` if the run completed
    ///     without an answer. A failed run gives `code == "chain_failed"`; cancelling gives `code == "cancelled"`.
    ///     Network errors and 5xx while polling are retried until the timeout.
    /// - Returns: Call `cancel()` to stop waiting. The run keeps going on the server.
    ///
    /// Display rules: show `healthNote.text` exactly as given, and only it when `healthNote.kind == .crisis`;
    /// always show `disclaimer`; lay out right to left when `isRightToLeft`.
    ///
    /// Feedback: `thumbs_up` / `thumbs_down` / `click` (tip title or follow-up question), on `run.startRequestId`.
    @discardableResult
    public func askGICoach(_ request: PassioNutritionAISDK.PassioGICoachRequest, timeout: TimeInterval = 120, progress: ((PassioNutritionAISDK.PassioChainStatus) -> Void)? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioGICoachRun>, PassioNutritionAISDK.PassioAPIError>) -> Void) -> PassioNutritionAISDK.PassioCancellable

    /// Returns hidden ingredients for a given food item
    /// - Parameters:
    ///   - foodName: Food name to search for
    ///   - completion: ``NutritionAdvisorIngredientsResponse``, NutritionAdvisor responds with a success or error response. If the response is successful, you will receive an array of ``PassioAdvisorFoodInfo`` hidden ingredients found in the searched for food item.
    ///
    /// Feedback: `accepted` / `rejected` (suggestion name), on `PassioAdvisorFoodInfo.requestId`.
    public func fetchHiddenIngredients(foodName: String, completion: @escaping PassioNutritionAISDK.NutritionAdvisorIngredientsResponse)

    /// Like the overload without options, with per-request AI options.
    public func fetchHiddenIngredients(foodName: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping PassioNutritionAISDK.NutritionAdvisorIngredientsResponse)

    /// Returns visual alternatives for a given food item
    /// - Parameters:
    ///   - foodName: Food name to search for
    ///   - completion: ``NutritionAdvisorIngredientsResponse``, NutritionAdvisor responds with a success or error response. If the response is successful, you will receive an array of ``PassioAdvisorFoodInfo`` visual alternatives for the searched for food item.
    ///
    /// Feedback: `accepted` (alternative), and `rejected` on the original extraction's request id.
    public func fetchVisualAlternatives(foodName: String, completion: @escaping PassioNutritionAISDK.NutritionAdvisorIngredientsResponse)

    /// Like the overload without options, with per-request AI options.
    public func fetchVisualAlternatives(foodName: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping PassioNutritionAISDK.NutritionAdvisorIngredientsResponse)

    /// Returns possible ingredients for a given food item
    /// - Parameters:
    ///   - foodName: Food name to search for
    ///   - completion: ``NutritionAdvisorIngredientsResponse``, NutritionAdvisor responds with a success or error response. If the response is successful, you will receive an array of ``PassioAdvisorFoodInfo`` ingredients showing what might be contained in the given food.
    ///
    /// Feedback: `accepted` / `rejected` (suggestion name), on `PassioAdvisorFoodInfo.requestId`.
    public func fetchPossibleIngredients(foodName: String, completion: @escaping PassioNutritionAISDK.NutritionAdvisorIngredientsResponse)

    /// Like the overload without options, with per-request AI options.
    public func fetchPossibleIngredients(foodName: String, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping PassioNutritionAISDK.NutritionAdvisorIngredientsResponse)

    /// Returns possible ingredients for a given food item
    /// - Parameters:
    ///   - ingredients: List of food ingredients name
    ///   - completion: ``[PassioFoodDataInfo]``, You will receive an array of ``PassioFoodDataInfo`` ingredients showing what might be contained in the given food.
    ///
    /// Feedback: `accepted` / `edited` (ingredient) / `rejected`, on `PassioFoodDataInfo.requestId`.
    public func predictNextIngredients(ingredients: [String], completion: @escaping ([PassioNutritionAISDK.PassioFoodDataInfo]) -> Void)

    /// Like the overload without options, with per-request AI options.
    public func predictNextIngredients(ingredients: [String], options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping ([PassioNutritionAISDK.PassioFoodDataInfo]) -> Void)

    /// Use this method for scanning nutrients from Packaged Product. This method returns ``PassioFoodItem``.
    /// - Parameters:
    ///   - image: Image for detecting nutrients
    ///   - resolution: Image resoultion for detection. Default Image resoultion is `512`, see ``PassioImageResolution`` for more options.
    ///   - completion: If the response is successful, you will receive ``PassioFoodItem`` or else you will receive nil value.
    ///
    /// Feedback: `accepted` / `edited` (field name, e.g. `calories`) / `rejected`, using the request id from `PassioAccountDelegate.responseReceived(metadata:)`.
    public func recognizeNutritionFactsRemote(image: UIImage, resolution: PassioNutritionAISDK.PassioImageResolution = .res_512, completion: @escaping (PassioNutritionAISDK.PassioFoodItem?) -> Void)

    /// Like the overload without options, with per-request AI options.
    public func recognizeNutritionFactsRemote(image: UIImage, resolution: PassioNutritionAISDK.PassioImageResolution = .res_512, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping (PassioNutritionAISDK.PassioFoodItem?) -> Void)

    /// Use this method to turn Flashlight on/off.
    /// - Parameters:
    ///   - enabled: Pass true to turn flashlight on or pass false to turn in off.
    ///   - torchLevel: Sets the illumination level when in Flashlight mode. This value must be a floating-point number between 0.0 and 1.0.
    public func enableFlashlight(enabled: Bool, level torchLevel: Float)

    /// Use this method to retrieve localized food data. The method will return `true` if the language setting is applied successfully.
    /// - Parameters:
    ///   - languageCode: A two-character string representing the ISO 639-1 language code (e.g., 'en' for English, 'fr' for French, 'de' for German).
    public func updateLanguage(languageCode: String) -> Bool

    /// Use this method to set the `Passio-Search-Config` header to customize search.
    /// Controls search behavior, data sources, and filtering options. All search and food endpoints support this header.
    ///
    /// - Parameters:
    ///   - config: A JSON string that contains the config data.
    ///
    /// ### Filter Configuration
    /// **Region Filters** - Control geographic filtering and boosting:
    /// - Accepts a map/object with region codes as keys and priorities (1-10) as values.
    /// - Priority 1 = HIGHEST preference, Priority 10 = LOWEST preference.
    /// - Valid codes: ISO2 codes (`us`, `gb`, `jp`), BCP47 codes (`en-US`, `en-GB`, `ja-JP`), or language codes (`en`, `ja`, `es`).
    /// - Example: `{"regionFilters": {"us": 1, "gb": 3, "ja": 1}}`
    /// - When `strictRegionMode = true`: Only shows items from specified regions (branded items only, generic items always included).
    /// - When `strictRegionMode = false`: Boosts matching regions in results.
    ///
    /// **Source Filters** - Strict filtering by data source:
    /// - Accepts an array of source names.
    /// - Valid sources: `fdc`, `firebase`, `legacy`, `openfood`, `passio`, `passio-foodai`.
    /// - Example: `{"sourceFilters": ["fdc", "passio"]}`
    /// - Always uses strict filtering (removes items not from specified sources).
    ///
    /// **Type Filters** - Filter by item category:
    /// - Accepts an array of item types.
    /// - Valid types: `generic`, `branded`, `recipe`.
    /// - Example: `{"typeFilters": ["branded", "generic"]}`
    /// - Always uses strict filtering (removes items not of specified types).
    ///
    /// **Strict Region Mode** - Control generic item handling:
    /// - `true` = Removes ALL items without country data (strict regional search).
    /// - `false` = Keeps items without country data (default, recommended).
    /// - `null` or omitted = Uses global default configuration.
    ///
    /// ### Data Source Configuration
    /// **Data Source Configs** - Control which data sources to query:
    /// - `passio` - Main Passio database (included: 100 results, max: 1000).
    /// - `edamam_ingredients` - Edamam ingredient database (included: 10, max: 50).
    /// - `edamam_recipes` - Edamam recipe database (included: 0, max: 25).
    ///
    /// ### Concern Flags
    /// **Ignore With Concern Flags** - Filter out items with specific data quality concerns:
    /// - Accepts an array of concern flag IDs (see `/napi/food/concernCodes` for full list).
    /// - Common codes:
    ///   - `1002` - Missing essential nutrients (calories/macros).
    ///   - `1100` - Invalid serving size.
    ///   - `1205` - Excessive sodium content.
    ///   - `1211` - Sum of nutrients exceeded 100g.
    ///   - `1300` - Missing ingredients list (branded items).
    /// - Example: `{"ignoreWithConcernFlags": [1002, 1100, 1211]}`
    ///
    /// ### Complete Example
    /// ```json
    /// {
    ///   "dataSourceConfigs": [
    ///     {"name": "passio", "requestResultCount": 100},
    ///     {"name": "edamam_ingredients", "requestResultCount": 10}
    ///   ],
    ///   "regionFilters": {"us": 1, "gb": 3},
    ///   "typeFilters": ["branded"],
    ///   "sourceFilters": ["fdc", "passio"],
    ///   "strictRegionMode": false,
    ///   "ignoreWithConcernFlags": [1002, 1100]
    /// }
    /// ```
    ///
    /// Notes:
    /// - Filters are applied AFTER search results are retrieved.
    /// - Caching is disabled when filters are active to ensure fresh results.
    /// - Generic items (USDA reference foods) are automatically exempted from region filtering by default.
    /// - Filtering reduces token costs by returning fewer results.
    @available(*, deprecated, message: "Use `updateSearchFilters(_:)` instead.")
    public func updateSearchConfiguration(config: String?)

    /// Sets the `Passio-Search-Config` header from a typed configuration. Pass `nil` to clear it.
    /// Writes the same header as the deprecated `updateSearchConfiguration(config:)`; the last call wins.
    /// The value is saved and sent on every request.
    public func updateSearchFilters(_ config: PassioNutritionAISDK.PassioSearchConfiguration?)

    /// Sets the default models for AI calls (`?model=`). Pass `nil` to use the server default.
    /// A call's `PassioRequestOptions.model` overrides these. Not saved; `configure` resets them
    /// to `PassioConfiguration.textModel` / `imageModel`.
    /// - Parameters:
    ///   - text: Model tag for text routes.
    ///   - image: Model tag for image, video and audio routes.
    public func updateModels(text: String?, image: String?)

    /// Sets the user profile sent as the `Passio-NutritionIP` header so AI tools can personalise answers.
    /// Pass `nil` to clear it. The value is saved and sent on every request.
    public func updateNutritionProfile(_ profile: PassioNutritionAISDK.PassioNutritionProfile?)

    /// When enabled, food results include product and brand image URLs (`X-Passio-Product-Images`).
    /// The value is saved and sent on every request.
    public func updateProductImages(enabled: Bool)

    /// Sends feedback on an earlier AI result. Feedback is free and improves the models.
    ///
    /// The item is validated, written to an on-disk queue and sent in a batch about 2 seconds later
    /// (or when the app goes to the background, or on `flushFeedback`). Network and server errors are
    /// retried with backoff, including incomplete receipts. Queues are isolated by SDK credentials
    /// and environment. When full, the queue rejects new submissions with `code == "feedback_queue_full"`
    /// rather than discarding pending items. Needs a unified (40-character) Passio key.
    /// - Parameters:
    ///   - feedback: Build it with a helper such as `PassioFeedback.edited(requestId, itemRef:note:)`
    ///     or `advisorFoodInfo.feedback(.accepted)`.
    ///   - completion: Called on the main queue once the batch is sent, or with `queued: true` when it
    ///     couldn't be sent yet. Local validation errors have `code == "invalid_feedback"`.
    public func sendFeedback(_ feedback: PassioNutritionAISDK.PassioFeedback, completion: ((Result<PassioNutritionAISDK.PassioFeedbackReceipt, PassioNutritionAISDK.PassioAPIError>) -> Void)? = nil)

    /// Sends several feedback items. See `sendFeedback(_:completion:)`. Rejection indexes refer to `items`.
    public func sendFeedback(_ items: [PassioNutritionAISDK.PassioFeedback], completion: ((Result<PassioNutritionAISDK.PassioFeedbackReceipt, PassioNutritionAISDK.PassioAPIError>) -> Void)? = nil)

    /// Sends queued feedback now. `completion` runs on the main queue when the queue is empty or a retry is scheduled.
    public func flushFeedback(completion: (() -> Void)? = nil)

    /// Reads back the feedback stored for a request id (for debugging). Completes on the main queue.
    public func fetchFeedback(requestId: String, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioFeedbackDetail>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Turns a shopping list into a shoppable cart link (Instacart today). Not billed.
    ///
    /// Always use the Passio redirect URL. Raw partner URLs are not returned and must not be built by hand.
    /// The SDK never opens the link; open `redirectUrl` (or `redirectUrl(source:)`) in Safari or an
    /// `SFSafariViewController`.
    /// - Parameters:
    ///   - items: Build them with `PassioShoppingItem.from(...)`. An empty list fails locally with `code == "invalid_input"`.
    ///   - options: Landing page title and image, and attribution. `sourceTool` defaults to the SDK platform.
    ///   - completion: Called on the main queue.
    ///
    /// Feedback: when the user opens the link, send `click` with `itemRef = "affiliate:" + affiliate`
    /// on the request id of the plan or recipe the list came from.
    public func createAffiliateLink(items: [PassioNutritionAISDK.PassioShoppingItem], options: PassioNutritionAISDK.PassioAffiliateLinkOptions? = nil, completion: @escaping (Result<PassioNutritionAISDK.PassioAIResponse<PassioNutritionAISDK.PassioAffiliateLink>, PassioNutritionAISDK.PassioAPIError>) -> Void)

    /// Use this method to set the `Passio-Product-Localization` header.
    /// Controls the language/region for product search results. Used to localize product names, descriptions,
    /// and leverage region-specific semantic search tools.
    ///
    /// - Parameters:
    ///   - localizationCode: Accepts BCP47 language tags or ISO 639-1 language codes (e.g., `"en"` for English, `"fr"` for French, `"de"` for German).
    /// - Returns: A Boolean value indicating whether the localization setting was applied successfully.
    ///
    /// ### Format
    /// Accepts BCP47 language tags or ISO 639-1 language codes:
    /// - `en-US` - English (United States)
    /// - `en-GB` - English (United Kingdom)
    /// - `ja-JP` - Japanese (Japan)
    /// - `es-MX` - Spanish (Mexico)
    /// - `fr-FR` - French (France)
    /// - `de-DE` - German (Germany)
    /// Or just language codes: `en`, `ja`, `es`, `fr`, `de`.
    ///
    /// ### What It Does
    /// - **Regional Semantic Search**: If a region-specific semantic search tool exists (e.g., `semantic_search_ja-jp`), it will be used automatically.
    /// - **Translation**: Response will be translated to the target language if different from source.
    /// - **Regional Preferences**: Results may be optimized for the specified region.
    ///
    /// ### Example
    /// ```swift
    /// updateProductLocalization(localizationCode: "en-US")
    /// ```
    @discardableResult
    public func updateProductLocalization(localizationCode: String?) -> Bool

    /// Use this method to submit User Created Food. The method will return `true` if the uploading of user food is successfull.
    /// - Parameters:
    ///   - item: Pass ``PassioFoodItem`` to sumbit it to Passio
    ///   - completion: You will receive ``PassioResult`` in completion.
    public func submitUserCreatedFood(item: PassioNutritionAISDK.PassioFoodItem, completion: @escaping PassioNutritionAISDK.PassioResult)

    /**
     Use this method to report incorrect food item
     
     - Parameters:
        - refCode: Reference code of food item
        - productCode: Product code
        - notes: Note if any (optional)
        - completion: You will receive ``PassioResult`` in completion.
     
     - Precondition: Either `refCode` or `productCode` must be present
     - Returns: It returns ``PassioResult`` that can be either an `errorMessage` or the `boolean` noting the success of the operation.
     */
    public func reportFoodItem(refCode: String = "", productCode: String = "", notes: [String]? = nil, completion: @escaping PassioNutritionAISDK.PassioResult)

    /// Get the junk food score from the ``PassioFoodItem``
    /// - Parameters:
    ///   - passioFoodItem: Pass ``PassioFoodItem`` to sumbit to Passio
    ///   - completion: You will receive ``PassioUPFRatingResult`` in completion.
    ///
    /// Feedback: `thumbs_up` / `thumbs_down` (`note` = why), on `PassioUPFRating.requestId`.
    public func fetchUltraProcessingFoodRating(passioFoodItem: PassioNutritionAISDK.PassioFoodItem, completion: @escaping PassioNutritionAISDK.PassioUPFRatingResult)

    /// Like the overload without options, with per-request AI options.
    public func fetchUltraProcessingFoodRating(passioFoodItem: PassioNutritionAISDK.PassioFoodItem, options: PassioNutritionAISDK.PassioRequestOptions?, completion: @escaping PassioNutritionAISDK.PassioUPFRatingResult)

    @objc deinit
}

extension PassioNutritionAI : PassioNutritionAISDK.PassioStatusDelegate {

    public func completedDownloadingAllFiles(filesLocalURLs: [PassioNutritionAISDK.FileLocalURL])

    public func completedDownloadingFile(fileLocalURL: PassioNutritionAISDK.FileLocalURL, filesLeft: Int)

    public func downloadingError(message: String)

    public func passioStatusChanged(status: PassioNutritionAISDK.PassioStatus)

    public func passioProcessing(filesLeft: Int)
}

extension PassioNutritionAI : PassioNutritionAISDK.PassioAccountDelegate {

    public func tokenBudgetUpdated(tokenBudget: PassioNutritionAISDK.PassioTokenBudget)

    /// Called for every API response the SDK receives, after the method's own completion.
    /// Called on a background thread.
    public func responseReceived(metadata: PassioNutritionAISDK.PassioResponseMetadata)
}

extension PassioNutritionAI {

    public func getSupportedDevice(for position: AVCaptureDevice.Position = .unspecified, preset: AVCaptureSession.Preset = .high) -> [PassioNutritionAISDK.CapturingDeviceType]

    public func setCapturingDevice(capturingDevice: PassioNutritionAISDK.CapturingDeviceType)
}

extension PassioNutritionAI.FramesPerSecond : Equatable {
}

extension PassioNutritionAI.FramesPerSecond : Hashable {
}

extension PassioNutritionAI.FramesPerSecond : RawRepresentable {
}

/// Estimated nutrition. Every value is optional.
public struct PassioNutritionEstimate {

    /// kcal
    public let calories: Double?

    public let proteinGrams: Double?

    public let carbsGrams: Double?

    public let fatGrams: Double?

    public let fiberGrams: Double?

    public let sugarGrams: Double?

    public let sodiumMg: Double?
}

/// This object will decipher the Nutrition Facts table on packaged food
public class PassioNutritionFacts {

    public init()

    public enum ServingSizeUnit : String {

        case g

        case ml

        case mg

        case mcg

        /// Creates a new instance with the specified raw value.
        ///
        /// If there is no value of the type that corresponds with the specified raw
        /// value, this initializer returns `nil`. For example:
        ///
        ///     enum PaperSize: String {
        ///         case A4, A5, Letter, Legal
        ///     }
        ///
        ///     print(PaperSize(rawValue: "Legal"))
        ///     // Prints "Optional(PaperSize.Legal)"
        ///
        ///     print(PaperSize(rawValue: "Tabloid"))
        ///     // Prints "nil"
        ///
        /// - Parameter rawValue: The raw value to use for the new instance.
        public init?(rawValue: String)

        /// The raw type that can be used to represent all values of the conforming
        /// type.
        ///
        /// Every distinct value of the conforming type has a corresponding unique
        /// value of the `RawValue` type, but there may be values of the `RawValue`
        /// type that don't have a corresponding value of the conforming type.
        public typealias RawValue = String

        /// The corresponding value of the raw type.
        ///
        /// A new instance initialized with `rawValue` will be equivalent to this
        /// instance. For example:
        ///
        ///     enum PaperSize: String {
        ///         case A4, A5, Letter, Legal
        ///     }
        ///
        ///     let selectedSize = PaperSize.Letter
        ///     print(selectedSize.rawValue)
        ///     // Prints "Letter"
        ///
        ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
        ///     // Prints "true"
        public var rawValue: String { get }
    }

    public var foundNutritionFactsLabel: Bool { get }

    final public let titleNutritionFacts: String

    final public let titleServingSize: String

    final public let titleCalories: String

    final public let titleTotalFat: String

    final public let titleSaturatedFat: String

    final public let titleTransFat: String

    final public let titleCholesterol: String

    final public let titleSodium: String

    final public let titleTotalCarbs: String

    final public let titleProtein: String

    final public let titleDietaryFiber: String

    final public let titleTotalSugars: String

    final public let titleSugarAlcohol: String

    final public let titleIngredients: String

    public var titleAddedSugar: String

    public var titleVitaminD: String

    public var titleCalcium: String

    public var titleIron: String

    public var titlePotassium: String

    public var servingSizeQuantity: Double

    public var servingSizeUnitName: String?

    public var servingSizeGram: Double?

    public var servingSizeUnit: PassioNutritionAISDK.PassioNutritionFacts.ServingSizeUnit

    public var calories: Double?

    public var fat: Double?

    public var saturatedFat: Double?

    public var transFat: Double?

    public var cholesterol: Double?

    public var sodium: Double?

    public var carbs: Double?

    public var protein: Double?

    public var dietaryFiber: Double?

    public var sugars: Double?

    public var sugarAlcohol: Double?

    public var ingredients: String?

    public var totalSugars: Double?

    public var addedSugar: Double?

    public var vitaminD: Double?

    public var calcium: Double?

    public var iron: Double?

    public var potassium: Double?

    public var isManuallyEdited: Bool

    public var servingSizeText: String { get }

    public var caloriesText: String { get }

    public var fatText: String { get }

    public var saturatedFatText: String { get }

    public var transFatText: String { get }

    public var cholesterolText: String { get }

    public var sodiumText: String { get }

    public var carbsText: String { get }

    public var proteinText: String { get }

    public var dietaryFiberText: String { get }

    public var sugarsText: String { get }

    public var sugarAlcoholText: String { get }

    public var totalSugarsText: String { get }

    public var addedSugarText: String { get }

    public var vitaminDText: String { get }

    public var calciumText: String { get }

    public var ironText: String { get }

    public var potassiumText: String { get }

    public var isCompleted: Bool { get }

    public var description: String { get }

    public func clearAll()

    @objc deinit
}

extension PassioNutritionFacts {

    public func fromNutritionFacts(foodName: String, brand: String = "") -> PassioNutritionAISDK.PassioFoodItem
}

extension PassioNutritionFacts.ServingSizeUnit : Equatable {
}

extension PassioNutritionFacts.ServingSizeUnit : Hashable {
}

extension PassioNutritionFacts.ServingSizeUnit : RawRepresentable {
}

/// The user's profile, sent as the `Passio-NutritionIP` header so AI tools can personalise answers.
/// Set it with `updateNutritionProfile(_:)`.
public struct PassioNutritionProfile : Codable, Equatable {

    public var dietaryRestrictions: [String]

    public var allergies: [String]

    public var healthConditions: [String]

    public var goals: [String]

    public var recentBreakfasts: [String]

    public var recentLunches: [String]

    public var recentDinners: [String]

    public var recentSnacks: [String]

    public var preferenceNotes: [String]

    public init(dietaryRestrictions: [String] = [], allergies: [String] = [], healthConditions: [String] = [], goals: [String] = [], recentBreakfasts: [String] = [], recentLunches: [String] = [], recentDinners: [String] = [], recentSnacks: [String] = [], preferenceNotes: [String] = [])

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioNutritionProfile, b: PassioNutritionAISDK.PassioNutritionProfile) -> Bool
}

public enum PassioPantryItemSource : String {

    case seen

    case read

    case heard

    case typed

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioPantryItemSource : Equatable {
}

extension PassioPantryItemSource : Hashable {
}

extension PassioPantryItemSource : RawRepresentable {
}

public struct PassioPantryRecipeResult {

    public let detectedIngredients: [PassioNutritionAISDK.PassioDetectedPantryItem]

    /// `nil` when nothing usable was found; `notes` then says what to send.
    public let recipe: PassioNutritionAISDK.PassioGeneratedRecipe?

    public let unusedIngredients: [String]

    /// At most 3. Shop for them with `createAffiliateLink(items: PassioShoppingItem.from(missingIngredients:))`.
    public let missingIngredients: [String]

    /// Other meals the user could make. To get one, resubmit with `selectedMeal` set to the title and
    /// `ingredients = detectedIngredients.map(\.name)`, without media.
    public let alternateMeals: [String]

    public let notes: String

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

public enum PassioRecipeDifficulty : String {

    case easy

    case medium

    case hard

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioRecipeDifficulty : Equatable {
}

extension PassioRecipeDifficulty : Hashable {
}

extension PassioRecipeDifficulty : RawRepresentable {
}

public struct PassioRecipeIngredient {

    public let name: String

    public let quantity: Double?

    public let unit: String

    public let weightGrams: Double?

    public let preparation: String

    public let group: PassioNutritionAISDK.PassioRecipeIngredientGroup

    /// The user already has it (detected or a basic staple).
    public let onHand: Bool

    public let optional: Bool

    public let notes: String

    /// The linked Passio food, with a nutrition preview for this amount. `nil` when the ingredient didn't link.
    /// Log it with `fetchFoodItemFor(foodDataInfo:)`.
    public let food: PassioNutritionAISDK.PassioFoodDataInfo?
}

public enum PassioRecipeIngredientGroup : String {

    case main

    case sauce

    case seasoning

    case garnish

    case side

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioRecipeIngredientGroup : Equatable {
}

extension PassioRecipeIngredientGroup : Hashable {
}

extension PassioRecipeIngredientGroup : RawRepresentable {
}

public struct PassioRecipeMakeoverResult {

    public let originalTitle: String

    public let goal: String

    public let originalNutritionPerServing: PassioNutritionAISDK.PassioNutritionEstimate?

    public let recipe: PassioNutritionAISDK.PassioGeneratedRecipe?

    public let swaps: [PassioNutritionAISDK.PassioIngredientSwap]

    public let summary: String

    public let notes: String

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

public enum PassioRecipeMealType : String {

    case breakfast

    case lunch

    case dinner

    case snack

    case dessert

    case drink

    case any

    case unknown

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioRecipeMealType : Equatable {
}

extension PassioRecipeMealType : Hashable {
}

extension PassioRecipeMealType : RawRepresentable {
}

public struct PassioRecipeStep {

    public let number: Int

    public let title: String

    public let instruction: String

    public let durationMinutes: Double?

    public let heat: PassioNutritionAISDK.PassioCookingHeat

    public let temperatureC: Double?

    public let temperatureF: Double?

    public let donenessCue: String

    public let seasoningNote: String

    public let ingredientsUsed: [String]
}

public struct PassioRecognitionItem : Encodable {

    public let foodItem: PassioNutritionAISDK.PassioFoodItem

    public let date: String

    public let action: PassioNutritionAISDK.PassioLogAction?

    public let mealTime: PassioNutritionAISDK.PassioMealTime?

    public let resultType: PassioNutritionAISDK.PassioFoodResultType

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public struct PassioRecognitionResult : Encodable {

    public let mealName: String

    public let items: [PassioNutritionAISDK.PassioRecognitionItem]

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public struct PassioRecreatedDishResult {

    public let dishName: String

    public let identifiedFrom: String

    /// 0–1
    public let confidence: Double

    /// `nil` when the input isn't a dish.
    public let recipe: PassioNutritionAISDK.PassioGeneratedRecipe?

    /// To get one, resubmit with `selectedMeal` set to the title.
    public let similarDishes: [String]

    public let notes: String

    /// The `X-Request-ID` of the response. Use it for `sendFeedback`.
    public var requestId: String? { get }
}

/// Per-call options for AI methods.
public struct PassioRequestOptions : Equatable {

    /// Model tag for this call (`?model=`). Overrides `PassioConfiguration.textModel` / `imageModel`.
    public var model: String?

    /// Extra query parameters, for API options the SDK doesn't expose yet.
    public var extraQuery: [String : String]?

    public init(model: String? = nil, extraQuery: [String : String]? = nil)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioRequestOptions, b: PassioNutritionAISDK.PassioRequestOptions) -> Bool
}

/// Details about an API response: the request id, which model served it, billing and deprecation info.
public struct PassioResponseMetadata {

    /// The SDK's name for the call (the same string used for the token budget).
    public let apiName: String

    /// `X-Request-ID`. Use it to send feedback or when contacting Passio support.
    /// `nil` when a customer proxy strips the header.
    public let requestId: String?

    public let statusCode: Int

    /// `X-Model-Tag`: the model that served the response.
    public let modelTag: String?

    /// `X-Model-Requested`: the model that was asked for. When it differs from `modelTag`,
    /// the API fell back to another model.
    public let modelRequested: String?

    /// Set when the requested model is deprecated (`X-Model-Deprecated`).
    public let modelDeprecation: PassioNutritionAISDK.PassioModelDeprecation?

    /// Set when the API route itself is deprecated (`Deprecation` and `Link` headers).
    public let routeDeprecation: PassioNutritionAISDK.PassioRouteDeprecation?

    /// `X-Billed-Tokens-Total`
    public let billedTokens: Int?

    public let tokenBudget: PassioNutritionAISDK.PassioTokenBudget?
}

extension PassioResponseMetadata {

    /// Feedback for this response, or `nil` when the request id is missing (stripped by a proxy).
    public func feedback(_ label: PassioNutritionAISDK.PassioFeedbackLabel, itemRef: String? = nil, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback?
}

public typealias PassioResult = (Result<Bool, PassioNutritionAISDK.NetworkError>) -> Void

/// Parsed from the `Deprecation: @<unix seconds>` and `Link: <…>; rel="successor-version"` headers.
public struct PassioRouteDeprecation {

    public let sunset: Date?

    /// Path of the route that replaces this one.
    public let successor: String?
}

/// PassioSDKError will return the error with errorDescription if the configuration has failed.
public enum PassioSDKError : LocalizedError, Codable {

    case canNotRunOnSimulator

    case keyNotValid

    case licensedKeyHasExpired(String?)

    case licensedFileDoesNotExists

    case modelsNotValid

    case modelsDownloadFailed

    case noModelsFilesFound

    case noInternetConnection

    case notLicensedForThisProject

    /// A localized message describing what error occurred.
    public var errorDescription: String? { get }

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

extension PassioSDKError : Equatable {

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (lhs: PassioNutritionAISDK.PassioSDKError, rhs: PassioNutritionAISDK.PassioSDKError) -> Bool
}

/// Typed version of the `Passio-Search-Config` header. Set it with `updateSearchFilters(_:)`.
/// Empty lists and `nil` values are left out of the header, so the server defaults apply.
public struct PassioSearchConfiguration : Equatable {

    /// Which data sources to query and how many results to request from each.
    /// `resultCount = 0` disables a source; sources not listed use server defaults.
    public var dataSources: [PassioNutritionAISDK.PassioDataSourceConfig]

    /// Region code (BCP 47 such as `en-US`, ISO country such as `AU`, or language such as `ja`) to weight 1–10.
    /// It's a filter, not a boost, and the weight currently has no effect, so use `1`.
    public var regionFilters: [String : Int]

    /// `false` keeps items with no country data when region filters are set.
    public var strictRegionMode: Bool?

    /// Keep only these kinds of result. Empty keeps all.
    public var typeFilters: [PassioNutritionAISDK.PassioSearchResultType]

    /// Only inside the Passio source. Known values: `fdc`, `firebase`, `legacy`, `openfood`, `passio`,
    /// `Passio addition`, `passio-foodai`.
    public var sourceFilters: [String]

    /// Results must have all of these tags. Valid tags come from the food tag catalog.
    public var tagFilters: [String]

    /// Results must have none of these tags.
    public var excludeTagFilters: [String]

    /// Concern codes; items with any of these are removed.
    public var ignoreWithConcernFlags: [Int]

    /// `"self"` or a 16-hex-character customer hash. Mildly boosts that customer's Catalog Manager foods.
    public var preferCatalogCustomerHash: String?

    public init(dataSources: [PassioNutritionAISDK.PassioDataSourceConfig] = [], regionFilters: [String : Int] = [:], strictRegionMode: Bool? = nil, typeFilters: [PassioNutritionAISDK.PassioSearchResultType] = [], sourceFilters: [String] = [], tagFilters: [String] = [], excludeTagFilters: [String] = [], ignoreWithConcernFlags: [Int] = [], preferCatalogCustomerHash: String? = nil)

    /// The JSON value sent in the `Passio-Search-Config` header.
    public func toHeaderValue() -> String

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioSearchConfiguration, b: PassioNutritionAISDK.PassioSearchConfiguration) -> Bool
}

public struct PassioSearchNutritionPreview : Codable {

    public var calories: Int

    public let carbs: Double

    public let fat: Double

    public let protein: Double

    public let fiber: Double

    public var servingUnit: String

    public var servingQuantity: Double

    public var weightUnit: String

    public var weightQuantity: Double

    public init(result: PassioNutritionAISDK.NutritionPreviewResult)

    public init(calories: Int, carbs: Double, fat: Double, protein: Double, fiber: Double, servingUnit: String, servingQuantity: Double, weightUnit: String, weightQuantity: Double)

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// The kind of search result to keep, for `PassioSearchConfiguration.typeFilters`.
public enum PassioSearchResultType : String, CaseIterable {

    case generic

    case branded

    case recipe

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// A type that can represent a collection of all values of this type.
    public typealias AllCases = [PassioNutritionAISDK.PassioSearchResultType]

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// A collection of all values of this type.
    nonisolated public static var allCases: [PassioNutritionAISDK.PassioSearchResultType] { get }

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension PassioSearchResultType : Equatable {
}

extension PassioSearchResultType : Hashable {
}

extension PassioSearchResultType : RawRepresentable {
}

/// PassioServingSize for food Item Data
public struct PassioServingSize : Codable, Equatable, Hashable {

    public let quantity: Double

    public let unitName: String

    public init(quantity: Double, unitName: String)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioServingSize, b: PassioNutritionAISDK.PassioServingSize) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Hashes the essential components of this value by feeding them into the
    /// given hasher.
    ///
    /// Implement this method to conform to the `Hashable` protocol. The
    /// components used for hashing must be the same as the components compared
    /// in your type's `==` operator implementation. Call `hasher.combine(_:)`
    /// with each of these components.
    ///
    /// - Important: In your implementation of `hash(into:)`,
    ///   don't call `finalize()` on the `hasher` instance provided,
    ///   or replace it with a different instance.
    ///   Doing so may become a compile-time error in the future.
    ///
    /// - Parameter hasher: The hasher to use when combining the components
    ///   of this instance.
    public func hash(into hasher: inout Hasher)

    /// The hash value.
    ///
    /// Hash values are not guaranteed to be equal across different executions of
    /// your program. Do not save hash values to use during a future execution.
    ///
    /// - Important: `hashValue` is deprecated as a `Hashable` requirement. To
    ///   conform to `Hashable`, implement the `hash(into:)` requirement instead.
    ///   The compiler provides an implementation for `hashValue` for you.
    public var hashValue: Int { get }

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// PassioServingUnit for food Item Data
public struct PassioServingUnit : Equatable, Codable {

    public let unitName: String

    public let weight: Measurement<UnitMass>

    public init(unitName: String, weight: Measurement<UnitMass>)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioServingUnit, b: PassioNutritionAISDK.PassioServingUnit) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// One line of a shopping list sent to `createAffiliateLink`.
public struct PassioShoppingItem : Codable, Equatable {

    /// Required. The product to find, e.g. "chicken thighs".
    public var name: String

    /// Improves matching, e.g. `2`.
    public var portionQuantity: Double?

    /// Improves matching, e.g. "lb".
    public var portionSize: String?

    public init(name: String, portionQuantity: Double? = nil, portionSize: String? = nil)

    /// Returns a Boolean value indicating whether two values are equal.
    ///
    /// Equality is the inverse of inequality. For any values `a` and `b`,
    /// `a == b` implies that `a != b` is `false`.
    ///
    /// - Parameters:
    ///   - lhs: A value to compare.
    ///   - rhs: Another value to compare.
    public static func == (a: PassioNutritionAISDK.PassioShoppingItem, b: PassioNutritionAISDK.PassioShoppingItem) -> Bool

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

extension PassioShoppingItem {

    /// The recipe's ingredients to buy: those not on hand (or all of them). Uses `quantity` and `unit`,
    /// falling back to `weightGrams` in grams.
    public static func from(recipe: PassioNutritionAISDK.PassioGeneratedRecipe, onlyMissing: Bool = true) -> [PassioNutritionAISDK.PassioShoppingItem]
}

extension PassioShoppingItem {

    /// Items for `createAffiliateLink` from a humanized list, using the shopping names.
    public static func from(humanized: PassioNutritionAISDK.PassioHumanizedShoppingList) -> [PassioNutritionAISDK.PassioShoppingItem]
}

extension PassioShoppingItem {

    /// The plan's server-built shopping list.
    public static func from(mealPlan: PassioNutritionAISDK.PassioMealPlanResult) -> [PassioNutritionAISDK.PassioShoppingItem]
}

extension PassioShoppingItem {

    /// Items for `PassioPantryRecipeResult.missingIngredients` (names only).
    public static func from(missingIngredients: [String]) -> [PassioNutritionAISDK.PassioShoppingItem]

    /// The `shoppingList` of a plan from the deprecated `generateMealPlan(request:)`.
    public static func from(legacyPlan: PassioNutritionAISDK.PassioGeneratedMealPlan) -> [PassioNutritionAISDK.PassioShoppingItem]
}

public struct PassioSpeechRecognitionModel {

    public let action: PassioNutritionAISDK.PassioLogAction?

    public let meal: PassioNutritionAISDK.PassioMealTime?

    public let date: String!

    public let advisorFoodInfo: PassioNutritionAISDK.PassioAdvisorFoodInfo

    /// The `X-Request-ID` of the response this came from. Use it for `sendFeedback`.
    public var requestId: String? { get }

    public init(action: PassioNutritionAISDK.PassioLogAction?, meal: PassioNutritionAISDK.PassioMealTime?, date: String!, extractedIngridient: PassioNutritionAISDK.PassioAdvisorFoodInfo)
}

extension PassioSpeechRecognitionModel {

    /// Feedback on this item. `itemRef` defaults to the recognised name. `nil` without a request id.
    public func feedback(_ label: PassioNutritionAISDK.PassioFeedbackLabel, itemRef: String? = nil, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback?
}

/// PassioStatus is returned at the end of the configuration of the SDK.
public struct PassioStatus : Codable {

    /// The mode had several values . isReadyForDetection is full success
    public var mode: PassioNutritionAISDK.PassioMode { get }

    /// If the SDK is missing files or new files could be used. It will send the list of files needed for the update.
    public var missingFiles: [PassioNutritionAISDK.FileName]? { get }

    /// A string with more verbose information related to the configuration of the SDK
    public var debugMessage: String? { get }

    /// The error in case the SDK failed to configure
    public var error: PassioNutritionAISDK.PassioSDKError? { get }

    /// The version of the latest models that are now used by the SDK.
    public var activeModels: Int? { get }

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// Implement the protocol to receive status updates
public protocol PassioStatusDelegate : AnyObject {

    func passioStatusChanged(status: PassioNutritionAISDK.PassioStatus)

    func passioProcessing(filesLeft: Int)

    func completedDownloadingAllFiles(filesLocalURLs: [PassioNutritionAISDK.FileLocalURL])

    func completedDownloadingFile(fileLocalURL: PassioNutritionAISDK.FileLocalURL, filesLeft: Int)

    func downloadingError(message: String)
}

public struct PassioStoredFeedback {

    public let id: String

    public let requestId: String

    public let customerId: String?

    public let label: PassioNutritionAISDK.PassioFeedbackLabel

    public let score: Double

    public let itemRef: String?

    public let note: String?

    public let metadata: [String : Any]?

    public let clientEventId: String?

    /// The API route the rated request went to.
    public let route: String?

    public let modelTag: String?

    public let forwardStatus: PassioNutritionAISDK.PassioFeedbackForwardStatus

    /// Whether the server found the rated request. Search requests aren't traced.
    public let traceFound: Bool

    /// `true` when this `clientEventId` was already stored; the earlier row is returned.
    public let duplicate: Bool
}

public struct PassioSubstitute {

    /// 1 is the best option.
    public let rank: Int

    public let name: String

    /// Exact conversion and method.
    public let ratio: String

    public let bestFor: String

    public let tasteTextureImpact: String

    public let dietFlags: [String]

    public let nutritionNote: String
}

public struct PassioTokenBudget : Codable {

    public let budgetCap: Int

    public let periodUsage: Int

    public let requestUsage: Int

    public let apiName: String

    public var usedPercent: Float { get }

    public init()

    public func toString() -> String

    public func debugPrint()

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct PassioUPFRating : Decodable {

    public let rating: Int?

    public var chainOfThought: String

    public let highlightedIngredients: [String]

    /// The `X-Request-ID` of the response this came from. Use it for `sendFeedback`.
    public var requestId: String? { get }

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

extension PassioUPFRating {

    /// Feedback on this rating (`.thumbsUp` / `.thumbsDown`). `nil` without a request id.
    public func feedback(_ label: PassioNutritionAISDK.PassioFeedbackLabel, note: String? = nil) -> PassioNutritionAISDK.PassioFeedback?
}

public typealias PassioUPFRatingResult = (Result<PassioNutritionAISDK.PassioUPFRating, PassioNutritionAISDK.NetworkError>) -> Void

public struct Portion : Codable {

    public let weight: PassioNutritionAISDK.Weight?

    public let name: String?

    public let quantity: Double?

    public let suggestedQuantity: [Double]?

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public struct ResponseAlternative : Codable {

    public let displayName: String

    public let iconId: String

    public let labelId: String

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

/// PassioAlternateSearchNames contains alternate search names with search related data
public struct ResponseFood : Codable {

    public let alternatives: [PassioNutritionAISDK.ResponseAlternative]?

    public let results: [PassioNutritionAISDK.ResponseFoodItem]?

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public struct ResponseFoodItem : Codable {

    public let displayName: String

    public let internalName: String?

    public let brandName: String?

    public let iconId: PassioNutritionAISDK.PassioID

    public let type: String

    public let internalId: String

    public let portions: [PassioNutritionAISDK.ResponseIngredient.Portion]?

    public let ingredients: [PassioNutritionAISDK.ResponseIngredient]

    public let refCode: String?

    public let tags: [String]?

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public struct ResponseIngredient : Codable {

    public let id: String

    public let name: String

    public let iconId: String?

    public let timestamp: String?

    public let nutrients: [PassioNutritionAISDK.ResponseIngredient.NutrientUPC]?

    public let portions: [PassioNutritionAISDK.ResponseIngredient.Portion]?

    public let branded: PassioNutritionAISDK.ResponseIngredient.Branded?

    public let origin: [PassioNutritionAISDK.ResponseIngredient.Origin]?

    public let licenseCopy: String?

    public let tags: [String]?

    public var concerns: [Int]?

    public let refCode: String?

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    public struct NutrientUPC : Codable {

        public let id: Double?

        public let nutrient: PassioNutritionAISDK.ResponseIngredient.InternalNutrient?

        public let amount: Double?

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws
    }

    /// Component of ResponseIngredient decoding struct
    public struct InternalNutrient : Codable {

        public let name: String?

        public let unit: String?

        public let shortName: String?

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws
    }

    /// Component of ResponseIngredient decoding struct
    public struct Branded : Codable {

        public let owner: String?

        public let upc: String?

        public let productCode: String?

        public let ingredients: String?

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws
    }

    /// Component of ResponseIngredient decoding struct
    public struct Origin : Codable {

        public let source: String?

        public let id: String?

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws
    }

    /// Component of ResponseIngredient decoding struct
    public struct Portion : Codable {

        public let weight: PassioNutritionAISDK.ResponseIngredient.Weight?

        public let name: String?

        public let quantity: Double?

        public let suggestedQuantity: [Double]?

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws
    }

    /// Component of ResponseIngredient decoding struct
    public struct Weight : Codable {

        public let unit: String?

        public let value: Double?

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws
    }

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public typealias SDKDic = [String : Any]

public enum SDKLanguage : String {

    case en

    case de

    case auto

    /// Creates a new instance with the specified raw value.
    ///
    /// If there is no value of the type that corresponds with the specified raw
    /// value, this initializer returns `nil`. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     print(PaperSize(rawValue: "Legal"))
    ///     // Prints "Optional(PaperSize.Legal)"
    ///
    ///     print(PaperSize(rawValue: "Tabloid"))
    ///     // Prints "nil"
    ///
    /// - Parameter rawValue: The raw value to use for the new instance.
    public init?(rawValue: String)

    /// The raw type that can be used to represent all values of the conforming
    /// type.
    ///
    /// Every distinct value of the conforming type has a corresponding unique
    /// value of the `RawValue` type, but there may be values of the `RawValue`
    /// type that don't have a corresponding value of the conforming type.
    public typealias RawValue = String

    /// The corresponding value of the raw type.
    ///
    /// A new instance initialized with `rawValue` will be equivalent to this
    /// instance. For example:
    ///
    ///     enum PaperSize: String {
    ///         case A4, A5, Letter, Legal
    ///     }
    ///
    ///     let selectedSize = PaperSize.Letter
    ///     print(selectedSize.rawValue)
    ///     // Prints "Letter"
    ///
    ///     print(selectedSize == PaperSize(rawValue: selectedSize.rawValue)!)
    ///     // Prints "true"
    public var rawValue: String { get }
}

extension SDKLanguage : Equatable {
}

extension SDKLanguage : Hashable {
}

extension SDKLanguage : RawRepresentable {
}

/// PassioAlternateSearchNames contains alternate search names with search related data
public struct SearchResponse : Codable {

    public let alternateNames: [String]

    public let results: [PassioNutritionAISDK.PassioFoodDataInfo]

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct SynonymLang : Codable {

    public let synonym: String?

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

/// UPC Product decoding struct
public struct UPCProduct : Codable {

    public let id: String

    public let name: String

    public let nutrients: [PassioNutritionAISDK.UPCProduct.NutrientUPC]?

    public let branded: PassioNutritionAISDK.UPCProduct.Branded?

    public let origin: [PassioNutritionAISDK.UPCProduct.Origin]?

    public let portions: [PassioNutritionAISDK.UPCProduct.Portion]?

    public let qualityScore: String?

    public let licenseCopy: String?

    public let tags: [String]?

    /// Component of UPC Product decoding struct
    public struct NutrientUPC : Codable {

        public let id: Double?

        public let nutrient: PassioNutritionAISDK.UPCProduct.InternalNutrient?

        public let amount: Double?

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws
    }

    /// Component of UPC Product decoding struct
    public struct InternalNutrient : Codable {

        public let name: String?

        public let unit: String?

        public let shortName: String?

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws
    }

    /// Component of UPC Product decoding struct
    public struct Branded : Codable {

        public let owner: String?

        public let upc: String?

        public let productCode: String?

        public let ingredients: String?

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws
    }

    /// Component of UPC Product decoding struct
    public struct Origin : Codable {

        public let source: String?

        public let id: String?

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws
    }

    /// Component of UPC Product decoding struct
    public struct Portion : Codable {

        public let weight: PassioNutritionAISDK.UPCProduct.Weight?

        public let name: String?

        public let quantity: Double?

        public let suggestedQuantity: [Double]?

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws
    }

    /// Component of UPC Product decoding struct
    public struct Weight : Codable {

        public let unit: String?

        public let value: Double?

        /// Encodes this value into the given encoder.
        ///
        /// If the value fails to encode anything, `encoder` will encode an empty
        /// keyed container in its place.
        ///
        /// This function throws an error if any values are invalid for the given
        /// encoder's format.
        ///
        /// - Parameter encoder: The encoder to write data to.
        public func encode(to encoder: any Encoder) throws

        /// Creates a new instance by decoding from the given decoder.
        ///
        /// This initializer throws an error if reading from the decoder fails, or
        /// if the data read is corrupted or otherwise invalid.
        ///
        /// - Parameter decoder: The decoder to read data from.
        public init(from decoder: any Decoder) throws
    }

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws
}

public struct Weight : Codable {

    public let unit: String?

    public let value: Double

    /// Creates a new instance by decoding from the given decoder.
    ///
    /// This initializer throws an error if reading from the decoder fails, or
    /// if the data read is corrupted or otherwise invalid.
    ///
    /// - Parameter decoder: The decoder to read data from.
    public init(from decoder: any Decoder) throws

    /// Encodes this value into the given encoder.
    ///
    /// If the value fails to encode anything, `encoder` will encode an empty
    /// keyed container in its place.
    ///
    /// This function throws an error if any values are invalid for the given
    /// encoder's format.
    ///
    /// - Parameter encoder: The encoder to write data to.
    public func encode(to encoder: any Encoder) throws
}

public func printObject<T>(_ object: T) where T : Encodable

extension Array {

    public subscript(index: Int, default defaultValue: @autoclosure () -> Element) -> Element { get }

    public subscript(safeIndex index: Int) -> Element? { get }
}

extension UIImageView {

    @MainActor @preconcurrency public func loadPassioIconBy(passioID: PassioNutritionAISDK.PassioID, entityType: PassioNutritionAISDK.PassioIDEntityType, size: PassioNutritionAISDK.IconSize = .px90, completion: @escaping (PassioNutritionAISDK.PassioID, UIImage) -> Void)

    @MainActor @preconcurrency public func loadImage(from url: URL, placeholder: UIImage? = nil)
}

extension Date {

    public var timeSince: Double { get }

    public func convertDate(dateFormat: String) -> String
}

infix operator .+ : DefaultPrecedence

infix operator ./ : DefaultPrecedence
```